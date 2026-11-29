# Directus under ordinary load

Research for [cyc-seattle/platform#426](https://github.com/cyc-seattle/platform/issues/426). It was gathered
read-only on 2026-11-29 from the `platform` code at `0edf79d5`, `kubectl` on prod, Cloud Logging (Directus's
container logs and the load balancer's request logs), and Cloud Monitoring.

## Summary

Directus isn't short of CPU or memory. It's one Node process, and anything that holds its event loop for
more than about half a second makes Directus refuse every request, its own health check included. With one
replica and a 1 s probe timeout, Kubernetes and the load balancer then pull the only pod, and a stall of a
few seconds turns into an outage. The things that stall it are work Directus does in-process on each
write (the draft results recalculation), and bursts of reads (the website publish, the syncs, a deploy's
schema apply). So the plan is: stop a short stall from becoming an outage, then move the heavy work off the
event loop and send less of it, and only then add a second replica.

## What's deployed

### The Deployment

From `stacks/backend/cluster.ts` and the live Deployment:

| Setting                    | Value                                                                     |
| -------------------------- | ------------------------------------------------------------------------- |
| Image                      | `directus/directus:12.3.1` (12.7.0 is out)                                |
| Replicas                   | 1, annotated `safe-to-evict: "false"` (cyc-seattle/isthmia#253)           |
| CPU                        | request 500m, limit 1                                                     |
| Memory                     | request = limit = 768Mi (`src/workload.ts` sets the limit to the request) |
| Readiness probe            | `GET /server/ping`, period 10 s, **timeout 1 s**, failure threshold 3     |
| Liveness probe             | none                                                                      |
| Load balancer health check | `HealthCheckPolicy` on `/server/ping`, GCP's default timing               |
| DB pool                    | min 0, max 10                                                             |
| Cache                      | none set, so `CACHE_ENABLED=false`; no Redis                              |
| `PRESSURE_LIMITER_*`       | none set, so Directus's defaults (below)                                  |

Directus 12.3.1's defaults (`packages/env/src/constants/defaults.ts`):

| Variable                                         | Default                                |
| ------------------------------------------------ | -------------------------------------- |
| `PRESSURE_LIMITER_ENABLED`                       | `true`                                 |
| `PRESSURE_LIMITER_SAMPLE_INTERVAL`               | 250 ms                                 |
| `PRESSURE_LIMITER_MAX_EVENT_LOOP_UTILIZATION`    | 0.99                                   |
| `PRESSURE_LIMITER_MAX_EVENT_LOOP_DELAY`          | 500 ms                                 |
| `PRESSURE_LIMITER_MAX_MEMORY_RSS` / `_HEAP_USED` | off                                    |
| `PRESSURE_LIMITER_RETRY_AFTER`                   | off, so a 503 carries no `Retry-After` |

In `api/src/app.ts` the limiter is the first middleware, ahead of the request logger and every route. So
under pressure Directus answers `/server/ping` with "Service api is unavailable. Under pressure" too, and
none of those 503s reach Directus's own log. They show only in the load balancer's log, as
`response_sent_by_backend`.

### The cluster

It's GKE Autopilot: four nodes today (two `nap-` nodes Autopilot provisioned, two `pool-1`), each between 2%
and 26% CPU. The `prod` namespace has a quota of 3 CPU and 8Gi, and a pod may request at most 2 CPU and 4Gi.
Autopilot bills a pod's requests. When the 20:46 deploy rolled Directus, its new pod waited about a minute
on `FailedScheduling` (insufficient CPU) while Autopilot found room.

### Measured use

Cloud Monitoring, per minute, 19:30–21:20 UTC: Directus's CPU peaked at 0.83 cores and sat at 0.4–0.7 during
each incident. Its memory peaked at 290Mi of 768Mi. Neither limit was reached on a one-minute average.
That's what you'd expect from a single-threaded process whose trouble is stalls, not throughput.

## What each write sets off

### Draft results (`stacks/backend/frozen-plans.cjs`)

After each write, Directus's `items.create`, `items.update` and `items.delete` actions call
`draftsChangedBy`, which decides which draft Financial Plans' results the write changes:

- A write to any of the catalog (`products`, `program_areas`, `accounts`, `qualifications`,
  `qualification_covers`, `boat_classes`, `assets`, `boats`, `staff_roles`, `staff_levels`, `programs`,
  `program_boat_classes`, `offerings`), `organizations` or `organization_cost_accounts` marks **every** draft,
  whatever its year or organization, and whether or not it plans the row. There are 5 drafts today.
- A write to a plan or a plan's row marks only its own Financial Plan, if that's a draft.

`draftQueue` already debounces: a marked draft runs once writes to it stop for 1 s (`DRAFT_DELAY_MS`), or
10 s after the first (`DRAFT_MAX_WAIT_MS`), whichever comes first. Drafts run one at a time. So under a
steady stream of catalog writes, such as a backfill, Directus works out all 5 drafts again every 10 s, back
to back.

One run (`writeDraftResults`) takes a transaction that locks the draft, deletes its results, reads all 13
catalog tables whole (`select *`) plus the draft's plan rows, runs the engine's `computePlan`, and inserts
the results 500 rows at a time. The database reads are async, but `computePlan`, turning the rows into
engine input, and building the result rows are synchronous JavaScript on Directus's one event loop.

**How long a run takes isn't known**: the hook logs failures only, and Directus's request log doesn't show
work done after a response. Nothing in prod was measured; the first fix below adds the measurement.

Directus also runs every draft that has no results at start (`app.after`), so each deploy, and each
unfreeze, queues work too.

### The website publish (`stacks/backend/website-publish.cjs`)

A write to a website collection, or to a watched field of a catalog collection such as `offerings` or
`programs`, calls a debounced `publish`: 30 s quiet, at most 5 min. It then makes three calls to GitHub to
start csc-website's publish workflow. That costs Directus nothing much. The cost is the workflow, which
reads the site's collections and downloads each image through Directus's `/assets/` (originals, no
transforms), about 50–120 files a run. Directus streams each from Cloud Storage.

During the catalog backfill the backfill paused for more than 30 s between bursts, so Directus started the
publish workflow 6 times in 5 minutes (21:07, 21:09, 21:10, 21:10, 21:11, 21:12), and 372 asset downloads
landed between 21:07 and 21:14.

### Other hooks and flows

- `community-query-guard.cjs` runs on `items.query`, but only for users with a row-filtered read rule (the
  Community role), not for the syncs, the publish, or admins.
- `catalog-rules.cjs` and `frozen-plans.cjs` reinstall their triggers on schema events, debounced 1 s.
- `link-preview.cjs` fetches a page for each new or changed link.
- There are no Directus Flows.

## Other load

| Source                      | When                 | Shape                                                                                                                                                                                                                         |
| --------------------------- | -------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| clubspot-sync               | `0 * * * *`          | Reads ~10 collections in parallel, `limit: -1` paged at 500 rows (`src/syncs/runtime/client.ts`), then writes. 562 requests in its first minute at 21:00, many taking 400–900 ms.                                             |
| gsuite-sync                 | `30 * * * *`         | `run.ts` reads ~10 collections at once with `Promise.all`, each paged at 500, plus ~70 `sync_tasks` PATCHes a minute.                                                                                                         |
| calendar-import             | `15 2 * * *`         | Nightly.                                                                                                                                                                                                                      |
| MCP                         | on demand            | Claude Code over `/mcp`; a handful of requests a minute.                                                                                                                                                                      |
| Readiness and health checks | constant             | About 42 requests a minute at idle.                                                                                                                                                                                           |
| Deploys                     | each merge to `main` | Directus restarts when an extension or migration changes. Today it rolled at 19:43, 20:17 and 20:46. The deploy then posts `/schema/diff` and `/schema/apply`, which resets Directus's schema cache, and patches permissions. |

Serializing a 500-row page to JSON is synchronous too, so 10 such reads at once hold the event loop just as
a recalculation does. With a pool of 10, they can also take every database connection.

## The incidents on 2026-11-29

From the load balancer's 5xx log (`failed_to_pick_backend` is "no healthy upstream"; `response_sent_by_backend`
is Directus's own 503, the limiter) and the probe events:

| UTC         | What failed                                                                                                                                                                   | What was running                                                                                                                                 |
| ----------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| 19:44–19:53 | 49 load-balancer 503s, both kinds. The deploy's own `/schema/apply` and a permission patch got 503s.                                                                          | A deploy: new pod up at 19:43, schema apply, permission patches, the publish workflow, both syncs' reads, MCP.                                   |
| 20:31       | A probe timeout (>1 s), then 7 load-balancer 503s, both kinds, mostly MCP and a curl check.                                                                                   | gsuite-sync's parallel reads and `sync_tasks` writes from 20:30, the publish workflow (124 asset downloads at 20:32), MCP. No catalog writes.    |
| 21:00–21:02 | Probe timeouts begin (16 by 21:15). No 503s reached clients.                                                                                                                  | clubspot-sync's reads.                                                                                                                           |
| 21:07–21:15 | 2 limiter 503s on the probe (21:09, 21:11), more timeouts, and 27 load-balancer 503s, nearly all from the limiter, on the backfill's writes and the publish workflow's reads. | The catalog backfill: writes to `offerings`, `programs`, `products`, `offering_schedule`; each marks all 5 drafts. The publish workflow 6 times. |

Two things stand out. The 21:09–21:11 503s came while the backfill wrote only about 20 rows a minute, so
request volume alone doesn't explain them; the 5 draft runs those writes set off is the likeliest cause. And
the 20:31 outage had no catalog writes at all: the syncs' parallel page reads and the publish did it alone.
So recalculation is one cause, not the only one: anything that stalls the loop for about a second takes the
pod out.

## Causes, ranked

1. **A short stall becomes an outage.** The limiter rejects everything once the event loop lags 500 ms,
   `/server/ping` included; the probe gives up after 1 s; and the only pod then leaves the load balancer.
   Every incident went through this. It's the amplifier, so it's ranked first even though it isn't the
   load.
2. **Draft recalculation runs on the event loop, for every draft, after every catalog write.** During a
   backfill that's 5 synchronous engine runs every 10 s. Evidence: the 21:09–21:11 limiter 503s at low
   write volume; the code path. Its duration is the main unknown.
3. **The publish workflow's bursts of reads**, which catalog writes start every 40 s or so during a
   backfill, and which download every image through Directus each time. Evidence: present at 19:44, 20:31
   and 21:07; 372 downloads in 7 minutes.
4. **The syncs' parallel, 500-row page reads.** Evidence: 400–900 ms responses and probe timeouts at 21:00;
   the 20:31 outage.
5. **Deploys.** A restart, a schema apply and the drafts with no results all land at once, on a pod that may
   wait for a node. Evidence: 19:44–19:53, three restarts today.

Not causes: CPU and memory limits (never reached on a minute's average, though the 1-CPU limit may throttle
short bursts of GC and I/O threads; GKE doesn't export throttling to confirm), and the database pool (no
pool timeouts logged).

## Fixes, in dependency order

Each step stands alone; later ones assume the earlier ones are in.

### 1. Measure (small PR)

- Log each draft run's duration, its Financial Plan, and what marked it, at `info`.
- A log-based metric and alert on load-balancer 503s for Directus, split by `statusDetails`, so a limiter
  503 and "no healthy upstream" are counted, since Directus logs neither.

Cost: a few lines and one alert. It tells us whether step 4 is the big win or a small one, so it comes
first.

### 2. Keep a slow pod in service (small PR, config only)

- Readiness probe: `timeoutSeconds: 5`, `failureThreshold: 6`, so a pod leaves the Service only after a
  minute of failures, not 30 s of 1 s timeouts.
- The load balancer's `HealthCheckPolicy` gets the same tolerance (`timeoutSec: 5`, and an unhealthy
  threshold to match). `WebService` already takes `healthCheck.timeoutSec` and `checkIntervalSec`.
- No liveness probe: one would restart Directus at exactly the moment it's busiest.

Cost: a pod that's truly hung stays in the load balancer about a minute longer. With one replica there's
nowhere else to send it anyway, so a slow answer beats "no healthy upstream".

### 3. Tune the pressure limiter (small PR, config, plus client retries)

- `PRESSURE_LIMITER_MAX_EVENT_LOOP_DELAY`: 500 → 2000 ms. Leave utilization at 0.99.
- `PRESSURE_LIMITER_RETRY_AFTER`: `5`, so a 503 says when to try again.
- Teach the syncs' client (`src/syncs/runtime/client.ts`) and the backfill scripts to retry a 503 after its
  `Retry-After`, a few times.

Cost: under real overload, requests wait longer before failing instead of failing fast, up to the load
balancer's 30 s. Turning the limiter off is the alternative, but it's Directus's only guard against
queueing past that timeout, so tuning beats removing.

### 4. Take the engine off the event loop (medium PR)

Run the synchronous part of a draft run (`computePlan` and building result rows) in a `node:worker_threads`
worker the hook starts once, from the bundled `planning-index.mjs`. The main thread keeps the database
reads and writes, which are already async, and the transaction and locks stay where they are. A frozen
plan's one-off run goes through the same worker.

Cost: a medium change to the hook, tested in PGlite and on the CI stack; the worker's memory (well inside
the 768Mi, which peaks at 290Mi); and copying the input to the worker, which is far cheaper than the
calculation. It fixes cause 2 whatever else writes, so it's worth doing even if step 5 lands too.

An alternative is to move draft runs out of Directus into their own Job or service, fed by a queue table.
That isolates them completely, but it's a new workload with its own deploy, so it's only worth it if step 1
shows a run takes many seconds.

### 5. Recalculate less (small–medium PR)

- A catalog write waits longer: 30 s quiet and at most 2 min, in place of 1 s and 10 s. A write to a plan's
  own rows keeps 1 s and 10 s, since that's the planner watching their numbers.
- A catalog write to a row with a year (an offering) marks only the drafts of that year.
- An archived draft, if one can exist, isn't run until it's brought back.

Cost: after a catalog change, a draft's numbers trail by up to 2 minutes. The narrowing must err toward
running a draft: a wrong guess leaves stale numbers that look current, which is worse than a slow page. So
keep it to the year, and test it with the planning features. A change to how results are worked out
releases a new version (AGENTS.md), so this is a `fix:`.

### 6. Publish less often, and cheaper (two PRs: platform and csc-website)

- In `website-publish.cjs`, raise `QUIET_MS` to 2 min and `MAX_WAIT_MS` to 15 min.
- In csc-website, give the publish workflow a `concurrency` group with `cancel-in-progress`, so a newer
  dispatch replaces a running one instead of running beside it.
- In csc-website, download only images that changed since the last build (by `modified_on` or checksum,
  with the Actions cache), or read them from the bucket directly instead of through `/assets/`.

Cost: a content change takes up to 2 minutes longer to start publishing. The csc-website changes are that
repo's to review.

### 7. Gentler syncs (small PR)

- Cap the shared client's concurrent reads (say 3 at a time) in place of `Promise.all` over ~10
  collections.
- Batch `sync_tasks` updates into fewer PATCHes.

Cost: each sync takes somewhat longer; neither has a deadline tighter than its hour.

### 8. Right-size (small PR, config)

- CPU: request 1, limit 2, so short bursts of GC and I/O threads aren't throttled, and Autopilot keeps a
  larger slot for Directus, which also shortens the `FailedScheduling` wait on a deploy.
- Memory: leave at 768Mi; it peaks at 290Mi.

Cost: Autopilot bills the request, so this doubles Directus's CPU charge (an extra 500m, about $16 a month
at Autopilot's us-west1 list price). It doesn't fix stalls, which are single-threaded, so it comes after
the fixes that do.

### 9. A second replica (large; last)

What it needs:

- Redis, for Directus's cache, synchronization and messenger, which its docs require for more than one
  instance. Memorystore Basic 1GB lists at about $35 a month; a small Redis pod in the cluster costs a few
  dollars but is one more thing to run.
- The hooks to tolerate two copies of themselves. Each replica has its own in-memory `draftQueue` and
  publish debounce, so both would recalculate each draft (serialized by the advisory lock in `clearDraft`,
  but doubling the work) and both would start the publish workflow. These need a shared queue (a table or
  Redis) or a leader. The trigger installs are already idempotent.
- `minAvailable: 1`, and drop `safe-to-evict: "false"`.
- A check with Directus that a second replica doesn't count as an activation. A license is bound to the
  database and `PUBLIC_URL` (cyc-seattle/isthmia#172), so it likely doesn't, but AGENTS.md has us ask
  before anything that could activate a new Directus.

Cost: the Redis bill or upkeep, a second Directus pod (another 500m–1 CPU and 768Mi), and the hook changes.
It halves the blast radius of a stall but doesn't stop one, and with steps 2–7 in, ordinary load shouldn't
stall it. So it's last, and maybe not needed.

## Out of scope, noted

- Directus is 7 releases behind (12.3.1 → 12.7.0). Nothing here points at a Directus bug, but an upgrade
  might change the limiter or the asset path.
- Directus's request log is in pretty format, so slow-request queries in Cloud Logging need text matching.
  JSON logs (`LOG_STYLE=raw`) would make step 1's queries easier.
