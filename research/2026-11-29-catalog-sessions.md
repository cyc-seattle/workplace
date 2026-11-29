---
tags: [research, catalog, planning, clubspot, website]
---

# Sessions: the catalog concept CYC is missing?

A read-only design study, after the 2026 offering renames. The maintainer: "All of this is beginning to make me think
we're missing a concept, but I'm not sure what it is."

Read on 2026-11-29: the workplace's `.review/catalog-duplicates.md`, `plan-cleanup.md`, `catalog-2026.md` and
`catalog-backfill.md`; platform's `schemas/core.yaml`, `schemas/clubspot.yaml`, `schemas/planning.yaml`,
`docs/planning-schema.md`, `docs/planning-engine.md`, `src/planning/sync.ts` and `src/syncs/clubspot/offerings.ts`;
and [2026-11-27-plan-to-catalog.md](2026-11-27-plan-to-catalog.md) and
[2026-11-28-program-model.md](2026-11-28-program-model.md). Nothing was written to prod.

**Status:** the maintainer approved model B and all 12 decisions on 2026-11-29 ([section 5](#5-decisions)).

## The answer in short

- **Yes, a session is missing,** and it's one of three things behind the renaming day. A session is a named, dated
  time slot on one registration form, such as "Week 8, Aug 10 – 14" on Summer Sailing Camps 2026, shared by every
  program that runs in it. Today every offering carries its own copy of the slot's name and dates, so one week is
  written into 5 offerings and every plan's copy of them, and they drift.
- **The second thing is a matching problem.** The three Week 8s per camp program, and the up to four "Fall"s per race
  team, came from linking plan rows to Clubspot rows by exact dates. When the dates didn't agree (Clubspot's Week 8
  ended Aug 16, a typo), each plan line made its own catalog offering. A session gives every offering a key that
  doesn't depend on dates: program and session. The duplicates already in prod still need a merge.
- **The third is granularity.** Planners planned some programs by month (Adult Learn to Sail, Open Boating, Regatta
  Support) while Clubspot sold them by session. Sessions make the unit that's sold exist before anyone plans, so a
  plan picks sessions. They don't change what 2026's frozen plans did.
- **Not terms, and not templates.** Terms are a plan's money buckets, coarser than a session, and plan-only. The
  template that repeats from year to year is already the program (a Clubspot class is a program).
- **A session is what a family signs up for, one to one with a Clubspot session,** options included: K Pod's
  "Tue & Wed" and a regional team's "Weekends only" are sessions too. The first draft made options a name on the
  offering; checking every Clubspot session from 2024 to 2026 ([section 6](#6-checked-against-clubspot)) showed most
  options have dates of their own, which that draft couldn't hold.

## What's there today

- A catalog **offering** is one product for one dated period: `product_id`, `name`, `starts_on`, `ends_on`,
  `registration_form_id`, `price_cents`, `capacity`, `archived_at`, a `schedule` of weekdays and times, and
  `activities`. Program offerings link a Clubspot class and session.
- A **registration form** is one Clubspot camp, with `opens_on`.
- A **plan offering** links one catalog offering (`offering_id`, required) and keeps its own `starts_on` and
  `ends_on`, plus `term_id`, capacity, price, target enrollment and COGS rate. The engine reads plan offering dates only
  to sort terms; no number is worked out from them.
- The **plan-to-catalog sync** pushes a frozen plan's dates, capacity and price onto the catalog offerings, per offering.
- **Clubspot** has camps, sessions and classes. A session belongs to one camp and is offered to several classes
  (`clubspot_session_classes`). The mapping (decided 2026-11-27, M1): one class in one session is one offering.
- **Terms** are rows in the Operations Plan. There are no catalog terms.

## 1. Is a session the missing concept? Every case

| Case                                                                                                                                     | What happened                                                                  | Root cause                                                                                                                                              | Does a session fix it?                                                                                                                                           |
| ---------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Camp weeks named "June 22 - June 26" in Clubspot and "Guppies Sailing week of 2026-08-10" in drafts                                      | 54 offerings renamed to "Week 1" … "Week 10"                                   | Each offering carries the week's name                                                                                                                   | **Yes.** 10 session names, set once.                                                                                                                             |
| Clubspot's Week 8 ended Aug 16                                                                                                           | 5 offerings' dates fixed one by one; Clubspot still says Aug 16                | Each offering carries the week's dates                                                                                                                  | **Yes.** One session's dates. The Clubspot audit compares each class-session with its catalog session.                                                           |
| Three "Week 8"s for Guppies, Youth Beginner, Youth Intermediate, Teen Sailing and Teen Adventure                                         | One linked from A, F, FB and WG; one from N, C and WP; Clubspot's from no plan | Plan rows were matched to Clubspot rows by exact dates, and Week 8's didn't match; N, C and WP were re-created with new keys, so they made a second set | **Going forward.** Program and session is the match. The existing three still need a merge.                                                                      |
| Race teams: plan "Spring", "Summer", "Fall" (whole months) beside Clubspot "Entire Program" or "Race Team (11 Wks, 22 Ses): Mon + Wed …" | 45 renamed; up to 3 plan-made rows plus Clubspot's per season                  | Names and dates on each offering; date matching; plans used whole months                                                                                | **Yes** for names and dates: one "Fall" session per form, shared by the teams on it. **Going forward** for the duplicates.                                       |
| Spring team dates differ by a day (one team's first practice is Mon Mar 9, another's Tue Mar 10)                                         | Looks like drift                                                               | Each team's Clubspot session has its own dates                                                                                                          | **Yes.** Each session keeps its own dates, written once.                                                                                                         |
| K Pod fall: "Tuesdays and Thursdays", "Tuesdays and Wednesdays", "Wednesdays and Thursdays"                                              | Kept as names                                                                  | Each is a choice a family makes                                                                                                                         | **Yes.** Three sessions, "Tue & Thu", "Tue & Wed", "Wed & Thu", each named once; K Pod and L Pod share "Tue & Thu".                                              |
| Regional teams: "Entire Program", "Weekends Only", "Weekdays A-la-cart Sessions Deposit", "Drop-Ins"                                     | Kept as names                                                                  | Choices in one season, most with their own dates                                                                                                        | **Yes.** Each is a session with its own dates (Weekends only is Sep 19 – Nov 22), named once for both regional teams.                                            |
| Adult Learn to Sail "Weekdays, May 12th - 28th"                                                                                          | 18 renamed, by hand, to match the website                                      | The name carries the dates because nothing else shows them                                                                                              | **Yes.** Session "Weekdays", May 12 – 28; the site prints "Weekdays · May 12 – 28". Only Adult Learn to Sail uses it, which is fine.                             |
| Adult Learn to Sail planned by month ("Weekend May", "Weekday Jul")                                                                      | 3 never ran; plan rows don't line up with what was sold                        | Plans chose a unit Clubspot didn't sell                                                                                                                 | **From 2027.** The plan picks sessions that exist. 2026 needs the merge or archive.                                                                              |
| Open Boating planned May … Sep; sold as one "Summer"                                                                                     | Five plan rows against one Clubspot row                                        | Granularity                                                                                                                                             | **From 2027**, as above.                                                                                                                                         |
| Opti Regatta Support planned per month; sold per regatta (NWYRC 1/5, Pumpkin Bowl …)                                                     | Plan months against regatta rows                                               | Granularity                                                                                                                                             | **From 2027**, if each regatta is a session. Opti and ILCA Pumpkin Bowl have different dates, so they're two sessions.                                           |
| Clinics: "ILCA HP Weekend (Wk 1)" and "Opti HP Weekend 1"                                                                                | Names repeat the boat and the week                                             | Each offering carries the slot's name                                                                                                                   | **Partly.** Names lose the boat and dates. Clubspot keeps ILCA and Opti weekends as separate sessions, so they stay two catalog sessions until Clubspot has one. |
| Plan rows keep their own `starts_on` and `ends_on`                                                                                       | Renaming the catalog left A's and F's old dates in the plans                   | Dates are copied into each plan                                                                                                                         | **Yes**, if plan offerings drop their dates and read the session's.                                                                                              |
| Merchandise "All year", Boat charters "Sep"                                                                                              | Kept                                                                           | Not program offerings                                                                                                                                   | **Partly.** They get a session with no form ("2026", "September 2026"), or stay outside sessions: a decision below.                                              |
| ILCA Regatta Support and HP Clinics merged into other programs                                                                           | Products can't be archived; plans name them                                    | A program identity question                                                                                                                             | **No.** Unrelated to sessions.                                                                                                                                   |
| 2027 draft's date rules (camp weeks follow SPS, other offerings +1 year)                                                                 | Applied per offering                                                           | No shared slot to move                                                                                                                                  | **Yes.** A few dozen sessions move, not each of 259 offerings.                                                                                                   |

### Why not something else

- **Terms.** A term, such as Summer 2026, holds the camp weeks, the summer race team season and the summer clinics, so
  it's coarser than a session, and it's where a plan adds up P&L and pays bonuses. Two Financial Plans may cut terms
  differently. Making the term the catalog's slot would lose the week, which is what families buy.
- **A plan-to-catalog link problem.** That's real, and it's the cause of the triplicates, but it's a symptom of matching
  on dates. With sessions, the link is made by picking a program and a session, and the sync never has to guess.
- **Offering templates.** The thing that repeats is the program, which already exists. A template would be a second
  copy of a program's defaults.
- **Registration forms as the slot.** A form is a whole camp. It's the right parent for sessions, not a replacement.

The evidence that a session belongs to one form: every shared slot in 2026 is inside one Clubspot camp. Week 8 is
shared by 5 summer programs on Summer Sailing Camps. Labor Day's days are shared by the ILCA and Opti clinics on Summer High-performance
programs. Fall is Sep 7 – Nov 22 for the singlehanded teams and Sep 8 – Nov 1 for the doublehanded teams, two camps
and two forms. Nothing is shared across camps.

## 2. Proposed model

### `sessions` (new, catalog, `core.yaml`)

| Field                  | Type                                                                   | Note                                                                                                           |
| ---------------------- | ---------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `id`                   | uuid                                                                   |                                                                                                                |
| `name`                 | string, required                                                       | Week 8, Fall, Weekends only, Tue & Wed, HP Weekend 1, NWYRC 3: JAM Regatta. No dates and no program in it.     |
| `starts_on`            | date, required                                                         | Its first day                                                                                                  |
| `ends_on`              | date, required                                                         | Its last day                                                                                                   |
| `registration_form_id` | M2O `registration_forms`, nullable, restrict delete                    | The camp it's sold on. Empty until a Catalog Writer puts it on one. The form is the season above its sessions. |
| `clubspot_session_id`  | M2O `clubspot_sessions`, nullable, unique, declared in `clubspot.yaml` | Its Clubspot session, once linked                                                                              |
| `offerings`            | O2M alias                                                              |                                                                                                                |
| `sort`                 | integer                                                                | Week 1 before Week 10                                                                                          |
| `archived_at`          | timestamp                                                              | Soft delete                                                                                                    |

- **No `kind`.** Nothing behaves differently for a week, a season or a regatta.
- **No term.** Terms stay plan rows, and a plan offering keeps `term_id`.
- **One to one with Clubspot.** A Clubspot session, slot or option, is one catalog session, so the link is on the
  session and the offering doesn't keep its own.

### `offerings` changes

- Add `session_id`: M2O `sessions`, required, restrict delete.
- Drop `name`, `starts_on`, `ends_on`, `registration_form_id` and `clubspot_session_id`. They're the session's.
  What people see is the program and the session's name.
- Keep `product_id`, `price_cents`, `capacity`, `schedule`, `activities`, `clubspot_class_id`, `confirmed_count`,
  `archived_at`.
- One offering per product and session. Directus can't make the pair unique, so the engine warns about a repeat and
  the Clubspot audit reports one.

Offering = program × session. Week 8 Guppies is Guppies in Week 8. K Pod fall is K Pod in each of its three day
sessions.

### How plans reference offerings without copying them

- A plan offering keeps `offering_id` and `term_id`, and its plan-only inputs: capacity, price, target enrollment,
  COGS rate, note.
- **Drop `plan_offerings.starts_on` and `ends_on`.** The engine reads the session's dates through the offering. No
  number changes, since the engine only sorts terms by them, and frozen plans keep their saved results.
- The sync stops comparing dates. It compares capacity, price, schedule and activities, as now.
- **Planning a year** is picking program × session pairs that exist. For summer camps that's a grid of programs by
  weeks to tick.
- **Starting from another year's plan** makes next year's sessions first, one per last year's session, with the same
  name and the dates moved by the maintainer's rules (camp weeks follow SPS, others +1 year), on no form. Then it
  makes next year's offerings, program × new session, as it makes offerings today. A second draft started from the same
  plan reuses the sessions and offerings the first made.
- So the three-plans-three-Week-8s case can't recur: a plan line names Guppies and Week 8, and there's one of each.

### How Clubspot maps

| Clubspot                                                                                                      | Catalog                                                                                                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Camp                                                                                                          | Registration form (unchanged)                                                                                                                                                                            |
| Class                                                                                                         | Program (unchanged)                                                                                                                                                                                      |
| Session, slot or option: a camp week, a regatta, "Entire Program", "Weekends Only", "Tuesdays and Wednesdays" | One catalog session, linked by `sessions.clubspot_session_id`. Every class offered in it is one offering on that session, so a Clubspot session with 7 classes gives 7 offerings on one catalog session. |
| Class × session                                                                                               | One offering: its class by `clubspot_class_id`, its session through the catalog session (M1, unchanged in meaning)                                                                                       |

- clubspot-sync compares each linked session's name and dates with its Clubspot session, once per session, and each
  offering's cap with its capacity. One wrong Clubspot week is one finding.
- Clubspot sometimes splits one slot in two, such as ILCA HP Weekend 1 and Opti HP Weekend 1. Those stay two catalog
  sessions until Clubspot has one, which a later push from the catalog would make.

### The website

- It reads `sessions` (name, dates, form, sort) and an offering's session. `WEBSITE_CATALOG_READS` and
  the Website Build policy gain `sessions`.
- An offering shows as "Week 8 · Aug 10 – 14" or "Weekends only · Sep 19 – Nov 22", under the form's heading. The names stop carrying
  dates, so the dates can't disagree with the names.
- The Summer Camps page can show weeks as rows and programs as columns, from sessions, which it can't build cleanly
  today.
- "Only offerings on an unarchived form" becomes "only offerings whose session is on an unarchived form".
- Register goes to the session's form, as now through the offering's.

### Sail Team

- **Catalog → Sessions:** sessions grouped by form, with their offerings. Renaming a week or moving its dates is one
  edit.
- **An offering's form** picks program and session. Its dates show from the session, read-only.
- **Planning** adds offerings by picking sessions, and shows each plan offering's session and dates from the catalog.
- **Rosters:** the team rule ("a confirmed registration in an offering that ended in the last 12 months") reads the
  session's `ends_on` (`group-policies.cjs:345`, `community-rules.ts`).

### Vocabulary

The 2026-10 decisions kept "session" out of planning because it was Clubspot's word. Here it means exactly
Clubspot's sense, a dated slot in a camp, and the catalog session maps to Clubspot's, so the word fits. Planning keeps
"activity" for one dated, timed event.

## 3. What it fixes, and what it doesn't

**Fixes**

- A slot's name and dates live in one row. Renaming Week 8 or fixing its dates is one edit, not 5 offerings plus
  every plan's copies.
- Offerings get a key that isn't dates, so plan rows, Clubspot rows and next year's copies can't make duplicates.
- Plans stop copying dates, so a frozen plan can't hold dates the catalog has since corrected.
- Next year's date rules apply to a few dozen sessions, not every offering.
- The website gets the week and season structure it currently guesses from names.

**Doesn't fix**

- **The duplicates already in prod.** The three Week 8s, the race team seasons, Adult Learn to Sail's months and Open
  Boating's months still need merging into one offering each, and A and F are frozen.
- **Plans planned at the wrong grain.** 2026's frozen plans stay by month. From 2027 it's a planning practice to
  plan the sessions that will be sold, now with something to pick.
- **Repeated dates for day choices.** K Pod's three day sessions carry the same dates, so moving the season is
  three edits. 3 sessions in 2026 are like this.
- **Program identity,** such as HP Clinics and ILCA Regatta Support merged into other programs with products that
  can't be archived.
- **Clubspot's own data.** Clubspot still says Week 8 ends Aug 16 until someone fixes it there.

## 4. Migration, in dependency order

1. **Decide the 2026 merges first.** For each duplicate set, the offering to keep (Clubspot's where there is one) and
   whether frozen A and F are repointed. Without this, step 4 has nothing to merge into.
2. **Schema: add `sessions` and a nullable `offerings.session_id`.** Nothing else changes yet; every reader still
   works.
3. **Make the sessions, from a reviewed list.** A read-only script proposes one catalog session per Clubspot session that isn't archived, a placeholder or a test (2024 to 2027), with a short name ("Week 8",
   "Fall", "Weekends only"), and links it.
   Plan-made offerings with no Clubspot counterpart (Adult Learn to Sail months, Open Boating months, regatta months,
   merchandise, charters, and the 2027 draft's offerings) get sessions of their own, on no form. The maintainer reviews
   the list; a migration in `stacks/backend/migrations/` carries it, tested in PGlite, a no-op when run again.
4. **Merge duplicates.** Repoint each plan offering from a plan-made duplicate to the offering it duplicates, then
   archive the duplicate. For frozen A and F, a Plan Admin turns each back into a draft (`status` to `draft`, on its
   own, per [cyc-seattle/platform#415](https://github.com/cyc-seattle/platform/issues/415)), repoints, and freezes it
   again, as was done for the pods. Their results are worked out again when they're frozen again.
5. **Set every offering's `session_id`,** from its Clubspot session or the reviewed list.
6. **Switch readers to the session:** the website build, the Website Build policy, Sail Team's catalog and plans,
   clubspot-sync's audit and `offeringIdOf`, the roster rules, default views, `src/schema/index.ts`.
7. **Make `session_id` required; drop `offerings.name`, `starts_on`, `ends_on`, `registration_form_id` and
   `clubspot_session_id`.**
8. **Planning:** drop `plan_offerings.starts_on` and `ends_on`; the sync stops comparing dates; the `frozen-plans`
   copy makes next year's sessions before its offerings; `allocate-plan` and the docs, including the ER diagrams in
   `docs/planning-schema.md`. The published package's types change, so it's a breaking release.
9. **Sail Team:** Catalog → Sessions, the offering form, and picking sessions in a plan.
10. **Activity blocks:** `activity_blocks` and `activities.block_id` in the catalog, then the plan-to-catalog sync
    makes and updates them from the plan's blocks. Needs only catalog activities, which exist, so it can run beside
    steps 2 to 9.

Steps 6 to 10 split into PRs by repo; step 7 lands only after every reader in step 6 has deployed.

## 5. Decisions

All approved by the maintainer on 2026-11-29.

1. A catalog `sessions` collection, one to one with Clubspot's sessions, options included; an offering is program × session (model B, [section 6](#6-checked-against-clubspot)).
2. It's called "session", Clubspot's word in Clubspot's sense. Planning keeps "activity".
3. A session belongs to at most one registration form, empty until the form exists.
4. Every offering has a session, merchandise and charters included, with a year session for those.
5. No `kind` and no term on sessions.
6. Day choices and pricing options are sessions of their own, as in Clubspot.
7. Drop `name`, `starts_on`, `ends_on`, `registration_form_id` and `clubspot_session_id` from offerings, once every reader has moved to the session.
8. Drop `starts_on` and `ends_on` from plan offerings; the engine reads the session's. No number changes.
9. Repoint frozen A and F at the kept offerings by turning each back into a draft as a Plan Admin, repointing, and freezing it again, not by turning triggers off.
10. Starting a plan from another year's makes next year's sessions, moved by the date rules, then the offerings.
11. Each regatta is its own session, as Clubspot has them.
12. Catalog activity blocks: `activity_blocks` (date, optional name, `archived_at`) and `activities.block_id`, synced from the plan's blocks; staff and boat counts stay in the plan ([section 7](#7-activity-blocks-in-the-catalog)).

## 6. Checked against Clubspot

The maintainer asked whether options belong in sessions, since Clubspot makes each session × option a session of its
own. Every Clubspot session from 2024 to 2026 was read from prod on 2026-11-29 and sorted. Of 387, 113 are archived,
placeholders or tests, which leaves 274.

| Kind                            | Example                                                                             | 2024 | 2025 | 2026 | All | With 2+ classes |
| ------------------------------- | ----------------------------------------------------------------------------------- | ---: | ---: | ---: | --: | --------------: |
| Camp week                       | "August 10 - August 16"                                                             |   11 |   10 |   10 |  31 |              31 |
| Season                          | "Entire Program", J Pod's "Mondays and Wednesdays"                                  |   10 |   15 |   13 |  38 |               7 |
| Dated event or run              | a regatta, a clinic weekend, an Adult Learn to Sail run, an Open Boating day        |   21 |   68 |   36 | 125 |              42 |
| Option: choice of days          | K Pod fall "Tuesdays and Wednesdays"                                                |   10 |    0 |    3 |  13 |               1 |
| Option: bundle, subset or price | "Weekends Only", "July Only", "Full Program", "Drop-Ins", one day of a 5-day clinic |    9 |   15 |   24 |  48 |               3 |
| One-off lesson or info session  | "1 on 1 Nov 19 …"                                                                   |    1 |    3 |   15 |  19 |               0 |

- 189 of 274 sessions have one class. Camp weeks, Open Boating days, the singlehanded "Entire Program" and a few
  seasons are shared.
- Clubspot doesn't share a session even when the slot is the same: ILCA and Opti HP Weekend 1 are two sessions.
- 61 sessions are options. Only 4 span two classes, but options do share classes within a camp: K Pod is in 3 fall
  sessions, and each regional team is in "Entire Program", "Weekends Only" and "Weekdays A-la-cart".
- Most options have their own dates: Weekends Only is Sep 19 – Nov 22 in a Sep 7 – Nov 22 season, July Only is
  Jul 6 – 31. Only day choices share their season's dates exactly.

### Two models on three camps

**A**, the first draft: a session is the window, and an option is a name on the offering. **B**: a session is exactly a
Clubspot session, options included, and the registration form is the season above them.

| Camp                                                                                                                                              | A                                                                                                                                                                                                | B                                                                                                                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 2026 Summer Sailing Camps (10 weeks, 4–5 classes each, no options)                                                                                | 10 sessions; "Week 8 · Aug 10 – 14"                                                                                                                                                              | The same                                                                                                                                                                                     |
| 2026 Fall Doublehanded Race Team (4 day sessions, Sep 8 – Nov 1; K Pod in 3, "Tue & Thu" shared by K and L Pod)                                   | 1 session, "Fall"; K Pod's 3 offerings carry options. Website: "Fall · Sep 8 – Nov 1" with 3 choices                                                                                             | 4 sessions with the same dates. Website: "Tue & Wed · Sep 8 – Nov 1" under "Fall Doublehanded Race Team". Moving the season is 4 edits, and days are typed in both the name and the schedule |
| 2026 Fall Singlehanded Race Teams ("Entire Program" with 7 classes; "Weekends Only" and "A-la-cart" for both regional teams; 4 regattas; lessons) | Sessions: Fall, the regattas, the lessons. "Weekends only" is an option of Fall, so the website shows Sep 7 – Nov 22: wrong, it starts Sep 19. The sync finds a difference the catalog can't fix | Sessions: Fall, Weekends only (Sep 19 – Nov 22), Weekdays à la carte (Sep 7 – Nov 1), the regattas, the lessons. The website and the sync are exact                                          |

In both, staff type each session once and tick programs into it, the sync matches an offering by class and session,
and the plan picks program × session.

**Recommendation: B.** A wins only for day choices that share a season's dates (3 sessions in 2026), where B repeats
dates. A fails on bundles and subsets with their own dates (24 in 2026), and fixing it puts dates back on offerings.
B makes the Clubspot link exact and one per session. Sections 1 to 5 above describe B.

## 7. Activity blocks in the catalog

The maintainer wants blocks in the catalog too. A block groups catalog activities across offerings that happen
together, such as K Pod's day choices and L Pod on a Tuesday, so coaches and boats are counted once. Under B, blocks
are also what tie overlapping choices together: K Pod's "Tue & Thu" and "Tue & Wed" share Tuesday's practice.

- `activity_blocks` (catalog, `core.yaml`): `id`, `date` (required), `name` (optional, such as "Doublehanded
  Tuesday"), `archived_at`.
- `activities.block_id`: M2O `activity_blocks`, nullable, set null on delete. Directus can't check that a block's
  activities fall on its date, so the sync and an audit warn.
- Staff and boat counts stay in the plan (`plan_block_staff`, `plan_block_boats`) until actual staffing is designed.
- The plan-to-catalog sync makes and updates catalog blocks from the plan's, matched by date and the catalog activities
  they hold, and archives a catalog block the plan no longer has.
- Blocks are independent of sessions: a session is what's sold, a block is what happens on the water together. It's
  decision 12. It needs only catalog activities, so it can ship beside sessions.
