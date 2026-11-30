---
tags: [research, planning, catalog, sessions]
---

# Plan vs catalog: dates belong to the plan

For [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430), after the maintainer corrected the
model on 2026-11-30. Read-only: `platform` `main` at `7ab51fb9` (#439), the open branches named below, sail-team `main`
and `ungood/catalog-sessions`, and the prod dry run in `.review/catalog-sessions.md` (2026-11-29 17:30). Nothing was
written to prod, and nothing was pushed for this note.

## 1. The model, as the maintainer states it

> "I would expect to create programs as catalog facts first, but dates: sessions, offerings, schedules, etc... are all
> plan entities. We need to be able to plan them in draft mode before ever making them catalog entities; which would
> track actuals."

- **The catalog holds facts.** These are products and programs, and the **actuals**: the sessions, offerings, schedules,
  activities and activity blocks that were really sold or run. Actuals link to Clubspot, and registrations hang off them.
  A catalog row exists because something was put on sale or happened, not because someone planned it.
- **The plan holds intentions.** It holds planned sessions, offerings, schedules and activities, with their own names,
  dates, prices and capacities, and a planner edits them freely in a draft. Planning a 2028 offering never touches the
  catalog.
- **A frozen plan becomes actuals.** Once the board approves a Financial Plan, its planned sessions and offerings are
  made in the catalog. Each actual stays linked to the plan row it came from, so a report can compare plan with actual.

## 2. How that differs from what exists today

| Today                                                                                                                                                                                                                                                          | Where                                                                                                                                    | In the maintainer's model                                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Every plan offering must plan a catalog offering, which a Catalog Writer makes first.                                                                                                                                                                          | `schemas/planning.yaml` (`plan_offerings.offering_id`, required, restrict delete); `docs/planning-schema.md` "Catalog offering" and §433 | Planning comes first. A planned offering has no catalog row until the plan is approved.                                                                                                                                    |
| A plan offering's product and name are its catalog offering's. Its own `product_id` and `name` were dropped.                                                                                                                                                   | `stacks/backend/migrations/cyc0033-plan-offering-links.cjs`                                                                              | A planned offering has its own product and session (with name and dates).                                                                                                                                                  |
| cyc0033 made a catalog offering, on no form, for every plan offering with no reviewed match.                                                                                                                                                                   | `cyc0033-plan-offering-links.cjs` header                                                                                                 | Those are plans, not actuals. Prod holds 159 such plan-made catalog offerings: 54 duplicate a Clubspot offering and 105 have no Clubspot match, 79 of them for the 2027 draft (`.review/catalog-sessions.md` (a) and (b)). |
| Starting a plan from another year's makes next year's catalog offerings, so only a Catalog Writer can do it.                                                                                                                                                   | `stacks/backend/frozen-plans.cjs` `copyParent` (`CATALOG_OFFERINGS` insert); `docs/planning-schema.md` §287                              | A copy from another year makes only plan rows. Any Plan Admin can start one.                                                                                                                                               |
| Sync from plan compares the frozen plan in force with the catalog offerings its rows link to: capacity, price, the weekly schedule and the activities (and the dates, until #435). It archives catalog offerings the plan dropped. It never makes an offering. | `src/planning/sync.ts` `catalogDifference`; sail-team `src/directus/plan-sync.ts`, `src/components/catalog/plan-sync-review.tsx`         | Sync from plan also **makes** the actuals: a catalog session and offering for each planned one that has none, then keeps them up to date.                                                                                  |
| Plan rows keep `plan_offerings.starts_on`/`ends_on` and `plan_activities.date` (`plan_activity_blocks.date` too), but decision 8 of #430 dropped the offering's dates, so the engine would read the catalog session's.                                         | #430 decision 8; [cyc-seattle/platform#435](https://github.com/cyc-seattle/platform/pull/435)                                            | Reversed. The plan owns its dates. The engine reads only plan rows.                                                                                                                                                        |
| Catalog `sessions` and `activity_blocks`, one to one with Clubspot sessions, came in #432.                                                                                                                                                                     | `schemas/core.yaml`                                                                                                                      | They fit, as actuals.                                                                                                                                                                                                      |
| Catalog `offering_schedule` and `activities` are written by Sync from plan.                                                                                                                                                                                    | `schemas/core.yaml`, `src/planning/sync.ts`                                                                                              | They fit, as actuals. The plan's schedule is worked out from its activities, as the sync does now (`weekOf`).                                                                                                              |

Two more points:

- **The catalog offering is how two Financial Plans plan "the same offering"** (`research/2026-11-27-plan-to-catalog.md`,
  "What links to the catalog"). Without it, nothing ties 2026's "as originally planned" Guppies Week 3 to "re-planned
  for Fall"'s, apart from both linking to the same actual once one exists. The engine doesn't need that link; only
  plan-vs-actual reporting and Sync from plan's archive rule do.
- **The engine already reads plan dates.** `plan_activities.date` drives staffing and blocks, and `plan_terms`
  drive terms. Its offering's _name_ comes from the catalog (`src/planning/context.ts` `offeringName`, fed by sail-team
  `src/directus/plan-inputs.ts` and `frozen-plans.cjs` `resultRows`). That changes to the planned session's name.

## 3. A proposed shape

### Plan rows (`schemas/planning.yaml`)

- **`plan_sessions`** (new): `id`, `plan_id`, `name` (required, such as "Week 8" or "Tuesdays & Thursdays"), `starts_on`,
  `ends_on` (required), `sort`, and `session_id` (M2O catalog `sessions`, nullable, the actual it became). A planned
  session is in one plan, like every plan row. Program Plans that share a camp week each hold their own "Week 8", and
  Sync from plan makes one catalog session for them, matched by name and dates.
- **`plan_offerings`**: add `product_id` (required, a program or other product, back from cyc0033) and
  `plan_session_id` (required within the Financial Plan, like `term_id`). `offering_id` becomes **nullable**: the actual
  offering, set by Sync from plan. Drop `starts_on`/`ends_on`, since the planned session holds them (decision 8 again,
  applied in the plan instead of the catalog). Keep `capacity`, `price_cents`, `target_enrollment`, `cogs_rate`, `term_id`
  and `note`.
- **`plan_activities`** and **`plan_activity_blocks`**: unchanged. They're already plan entities with their own dates.
  A planned offering's weekly schedule is worked out from its activities, as `catalogDifference` does now.
- **Copying a Financial Plan** copies `plan_sessions` like any row and remaps `plan_session_id`. A copy for the **same
  year** keeps `session_id` and `offering_id`, the actuals, so the second plan compares with the same actuals. A copy
  from **another year** clears them and moves each planned session's dates by the date rules: camp weeks follow SPS,
  everything else +1 year. It makes no catalog rows, so it needs no Catalog Writer.

### From a frozen plan to actuals (Sync from plan)

Still a reviewed difference, refused on a draft, applied by a Catalog Writer:

1. **Sessions.** Each planned session with no `session_id`, or whose actual differs, shows a make or a change: name,
   dates, and the registration form, which the Catalog Writer picks. A form is one Clubspot camp, so it's an actual too.
   Planned sessions with the same name and dates across the plan's Program Plans make one catalog session.
2. **Offerings.** Each planned offering with no `offering_id` shows a make: product, the catalog session made in step 1,
   capacity and price. One that has an actual shows capacity, price, schedule and activities, as today.
3. **Archives.** An actual offering that a Financial Plan for the year planned, but the plan in force doesn't, shows an
   archive, as today.
4. **The link back.** Applying a make writes the new actual's id to `plan_sessions.session_id` and
   `plan_offerings.offering_id` in the plan in force, and in every other Financial Plan for that year with the same
   planned row. The frozen-plans triggers have to allow that one field on a frozen plan, as they allow `name` and
   `note`. To find "the same planned row" across copies without a key (platform#395 dropped keys), copies have to
   record what they were copied from. I recommend a nullable `copied_from_id` on `plan_sessions` and `plan_offerings`,
   set by `copyParent`. Plan-vs-actual then reads `plan_offerings.offering_id` → `offerings` → `registrations` and
   `confirmed_count`.

### Clubspot

Actuals stay one to one with Clubspot, as #430 decided: a catalog session is a Clubspot session, and a catalog offering
is a class in a session. After the sync makes them, staff build the Clubspot camp from them (as
`docs/planning-schema.md` already says) and link each one. clubspot-sync's audit could propose those links, matching a
session by its form, name and dates and an offering by its program. Clubspot sessions that no plan made, such as the
2024–2025 history, private lessons, or a drop-in added mid-season, become actuals with no plan row, as
`scripts/catalog-sessions.ts` proposes for Clubspot-linked offerings.

## 4. What to do with each PR and with prod's data

| Item                                                                                                                                                                                                               | State                                                                | Recommendation                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| [platform#432](https://github.com/cyc-seattle/platform/pull/432): `sessions`, `activity_blocks`, `offerings.session_id`                                                                                            | merged, deployed                                                     | **Keep.** They're the catalog's actuals.                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| [platform#433](https://github.com/cyc-seattle/platform/pull/433), [#436](https://github.com/cyc-seattle/platform/pull/436)–[#439](https://github.com/cyc-seattle/platform/pull/439): `scripts/catalog-sessions.ts` | merged; `--apply` not run                                            | **Keep the script, change what it applies.** Its sessions for Clubspot-linked offerings (and their names) still hold. Its merges of plan-made duplicates, and its sessions for plan-made offerings, move plans into the catalog, the reverse of the new model. Before any apply, drop those parts or replace them with the data move below.                                                                                                                               |
| [platform#434](https://github.com/cyc-seattle/platform/pull/434): readers go through the offering's session                                                                                                        | open                                                                 | **Keep, and merge after the apply.** The website, rosters, clubspot-sync, views and policies read actuals. It still needs every _actual_ offering to have a session first.                                                                                                                                                                                                                                                                                                |
| [platform#435](https://github.com/cyc-seattle/platform/pull/435) `feat!`: the sync stops comparing dates                                                                                                           | open                                                                 | **Close.** Under the new model the sync compares the planned session's name and dates with the catalog session's, and makes missing actuals. That's a new PR, after the plan schema change.                                                                                                                                                                                                                                                                               |
| [sail-team#152](https://github.com/cyc-seattle/sail-team/pull/152): catalog and plan screens read the session                                                                                                      | open                                                                 | **Split.** Keep the catalog screens (Catalog > Offerings, rosters, teams, household). Hold the plan-side changes (`plan-inputs.ts` naming the offering by its catalog session) until `plan_sessions` exists, then name it by the planned session.                                                                                                                                                                                                                         |
| [csc-website#43](https://github.com/cyc-seattle/csc-website/pull/43): the website reads the session                                                                                                                | open                                                                 | **Keep.** The website shows actuals. Merge after #434 deploys.                                                                                                                                                                                                                                                                                                                                                                                                            |
| Step 7 (drop the offering's own name, dates, form and Clubspot session; require `session_id`)                                                                                                                      | local only, branch `ungood/drop-offering-session-fields`, not pushed | **Hold.** It's still right for actuals, but it can't land until plan-made catalog offerings are gone and `copyParent` stops making catalog offerings.                                                                                                                                                                                                                                                                                                                     |
| Prod: 54 plan-made offerings duplicating a Clubspot offering (2026 plans)                                                                                                                                          | in prod                                                              | **Repoint, as the script proposes.** They're 2026 offerings that really sold, so the plan rows should point at the Clubspot actual (decision 9: unfreeze, repoint, refreeze), and the duplicates are archived.                                                                                                                                                                                                                                                            |
| Prod: 105 plan-made offerings with no Clubspot match (79 in the 2027 draft, 26 in 2026 plans)                                                                                                                      | in prod                                                              | **Move back into the plan.** A migration copies each one's product, name and dates into the new `plan_offerings` and `plan_sessions` columns, clears `offering_id`, and deletes the catalog offering if nothing else references it (no registrations, schedule or activities), else archives it. The 26 in frozen 2026 plans (Adult Learn to Sail and Open Boating months, regatta months) are a decision: actuals that ran under another name, or plans that never sold. |

## 5. Decisions for the maintainer

1. Plan rows own their dates through a new `plan_sessions`, and `plan_offerings` gains `product_id` and `plan_session_id` and loses its own `starts_on`/`ends_on`. _Recommended._ Alternative: keep dates on `plan_offerings` with no planned session (fewer tables, but every camp week is written once per program again).
2. `plan_offerings.offering_id` becomes nullable: the actual, set by Sync from plan. _Recommended._
3. Sync from plan makes the missing catalog sessions and offerings from the frozen plan in force, and the Catalog Writer picks each session's registration form when applying. _Recommended._
4. Applying a make writes the actual's id back into every Financial Plan for that year that holds the same planned row, which the frozen-plans rules allow as a one-field edit. _Recommended._ Alternative: the actual records the plan row instead (`offerings.plan_offering_id`), which covers one plan only.
5. Copies record `copied_from_id` on `plan_sessions` and `plan_offerings`, so the sync can find the same planned row across a year's Financial Plans. _Recommended._
6. A copy from another year makes no catalog rows, so any Plan Admin can start one (the hook stops requiring Catalog Writer). _Recommended._
7. Camp weeks follow SPS when copied to the next year. Today `calendar.yaml` has SPS's days off but not its last day of school, so this needs that date somewhere. _Recommended: a follow-up issue; until then camp weeks move 52 weeks and keep their weekday, and everything else moves +1 year._
8. Prod's 105 plan-made catalog offerings with no Clubspot match move back into the plan, and the catalog offerings are deleted where nothing references them. _Recommended._
9. The 54 plan-made duplicates of Clubspot offerings in 2026 plans are merged into the Clubspot actual, as the dry run proposes. _Recommended._
10. #435 is closed, and the sync's date comparison comes back as planned session vs catalog session. _Recommended._
11. sail-team#152 is split: catalog screens merge with #434; plan screens wait for `plan_sessions`. _Recommended._
12. #434 and csc-website#43 go ahead once the Clubspot-linked part of the session script is applied. _Recommended._
13. Step 7 waits until 8 and 9 are done and `copyParent` no longer makes catalog offerings. _Recommended._
