# Directus under ordinary load: what's left

Follow-up to [2026-11-29-directus-load.md](2026-11-29-directus-load.md) for
[cyc-seattle/platform#426](https://github.com/cyc-seattle/platform/issues/426). Gathered on 2026-12-06 from the
load balancer's request logs, Directus's container logs, `kubectl` on prod, and the `platform` and `sail-team` code
on `main`.

## Where things stand

Steps 1–5 of the 2026-11-29 plan shipped in
[cyc-seattle/platform#427](https://github.com/cyc-seattle/platform/pull/427) (probe and health-check tolerance,
the pressure limiter at 2 s with Retry-After, a 503 alert, a log of each draft run's duration) and
[cyc-seattle/platform#428](https://github.com/cyc-seattle/platform/pull/428) (the engine on a worker thread,
catalog writes waiting 30 s / 2 min). Since then:

| Load balancer 5xx for `directus.`, 2026-11-30 to 2026-12-06 | Count |
| ----------------------------------------------------------- | ----- |
| 503 `backend_connection_closed_before_data_sent_to_client`  | 215   |
| 503 `failed_to_connect_to_backend`                          | 1     |
| 500 `response_sent_by_backend`                              | 1     |
| 503 from the pressure limiter                               | 0     |
| 503 "no healthy upstream" (`failed_to_pick_backend`)        | 0     |

So the stalls are fixed. What's left is one connection bug and the load the plan page puts on Directus.

## Findings

### The keep-alive race (fixed by platform#469)

Node closes an idle connection after 5 s (`server.keepAliveTimeout`). Google's load balancer reuses one for up to
600 s. A request sent just after Directus closes a connection gets a 503 without reaching Directus. On 12-06 the
plan page's last request finished at 18:21:59.1, its next 20 requests went out at 18:22:04.5, and all 20 got 503s.
None of them appear in Directus's log. [cyc-seattle/platform#469](https://github.com/cyc-seattle/platform/pull/469)
sets `SERVER_KEEP_ALIVE_TIMEOUT` to 620 s and `SERVER_HEADERS_TIMEOUT` to 621 s. Directus copies every `SERVER_*`
setting onto its Node server (`api/src/server.ts`, `getConfigFromEnv('SERVER_')`).

### The plan page polls everything every 5 s

While a draft Financial Plan is open, sail-team reads it again on a timer:

- its inputs, about 25 collections filtered to its plans, every 5 s (`src/directus/plan-inputs.ts:564`)
- its results, about 9 collections, every 5 s, or every 2 s while they're missing
  (`src/model/financial-plans.ts:288`, `src/hooks/use-financial-plan.ts`)

That's about 35 requests every 5 s from one open tab, whether or not anything changed. Between 18:00 and 19:00 UTC
on 12-06 the page loaded its inputs 409 times, about 4,000 requests, with no writes to any plan. Under that load,
reads that take 70–300 ms alone took 1–3 s. The page only polls in the tab you're looking at, since React Query
stops polling a hidden tab by default.

### Draft runs take seconds

| Since 2026-11-30 | Value |
| ---------------- | ----- |
| Runs             | 160   |
| Average          | 4.8 s |
| Longest          | 13 s  |

They no longer stall Directus, but the planner waits that long to see their numbers. A run clears the draft,
reads all 13 catalog tables whole plus the draft's plan rows, runs the engine on the worker, and inserts the
results 500 rows at a time, all in one transaction (`writeDraftResults`). Nothing yet says which part is slow.
A catalog write still marks every draft, whatever its year, so one catalog edit costs about 5 × 5 s of runs.

### The rest

- The website publish downloads about 125 images a run, once a day now, against 2,233 on 11-30. The publish
  workflow has no `concurrency` group, so two dispatches close together still run side by side.
- gsuite-sync still reads with `Promise.all`, but no 503 has come from a sync since 11-30.
- Directus runs at about 200m CPU and 311Mi on one replica.

## Plan, in dependency order

1. **Keep-alive** (platform, done): [cyc-seattle/platform#469](https://github.com/cyc-seattle/platform/pull/469).
2. **Poll one value, not 35 collections** (sail-team, medium). While a draft is open, read only its
   `plan_results.calculated_at` every 5 s, which changes after every input change, since every input change
   reruns the draft. Read the inputs and results again only when that value changes, and right after this tab
   saves. A draft with no results yet keeps checking until they arrive. One open tab drops from about 35 requests
   every 5 s to 1.
3. **Faster draft runs** (platform). First split the duration log into its parts (reads, engine, writes), then fix
   what's slow: likely reading only the catalog rows the draft uses, and marking only the drafts of the written
   row's year (the 2026-11-29 plan's step 5, not yet done). Aim for under 2 s. This changes how results are worked
   out, so it releases a new version.
4. **Publish runs one at a time** (csc-website, small). A `concurrency` group with `cancel-in-progress` on
   `publish.yml`.
5. **Close #426** after a week of ordinary use with no Directus 503 alert, including a plan-editing session, both
   syncs and a publish.

Dropped from the 2026-11-29 plan unless the alert says otherwise: gentler syncs (step 7), more CPU (step 8) and a
second replica with Redis (step 9). None of today's evidence points at them.
