---
tags: [research, planning, catalog, sessions, seasons]
---

# Seasons, sessions and options

For [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430), after the maintainer found on
2026-11-30 that the planning calendar shows J Pod's 2026 offerings as "Mar 1" and "Sep 1" instead of "Spring" and
"Fall". The maintainer: "we somehow lost a concept when we removed the names from offerings. It's a grouping of
offerings by 'season': Spring, Summer, Fall... which is how we think about things, more so than by session."

Read on 2026-11-30: platform `main` at `84cc17ca`
([cyc-seattle/platform#454](https://github.com/cyc-seattle/platform/pull/454)), its `docs/planning-schema.md`,
`schemas/core.yaml`, `schemas/planning.yaml`, `src/planning/` and `stacks/backend/` (`frozen-plans.cjs`,
`catalog-rules.cjs`); sail-team `main` at `40e66072`; csc-website `main` (`src/lib/model.ts`);
[2026-11-29-catalog-sessions.md](2026-11-29-catalog-sessions.md) and
[2026-11-30-plan-vs-catalog.md](2026-11-30-plan-vs-catalog.md); and prod's terms, planned sessions, catalog sessions,
program groups and Clubspot camps, read through Directus. Nothing was written to prod.

**Status:** revised three times on 2026-11-30 as the maintainer answered. The shape now is
[(d) seasons](#3-d-seasons): a season is what a Clubspot camp was, planned first, made in the catalog by Sync from
plan, and linked to a Clubspot camp after. Decided so far:

- It's called a **season**, not a camp ("Adults don't do summer camps"). The synced table stays `clubspot_camps`.
- Terms go. The maintainer: "'term' or 'season' was just an artifact of" how each Clubspot camp was set up.
- The catalog has its own seasons, made by Sync from plan, because Sync from plan runs before the Clubspot camp
  exists. The order is: update the plan → Sync from plan → Sync to Clubspot
  ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)), which makes the camp.
- A catalog session points at its catalog season, and the Clubspot camp link moves from the session to the season.
- A season's name is short, "Spring", and longer names are put together from it and the program's.
- Every planned session in a Program Plan is in a season.

## The answer in short

- **Three levels.** A **season** groups what's sold together for part of the year, such as Doublehanded's Spring. A
  **session** is a dated slot in it, such as Week 8 or "Weekends only". Model B's session already holds options, one
  to one with Clubspot's sessions, and stays.
- **Today the season has no home.** The plan has `plan_terms`, which within each program area are the area's Clubspot
  camps, apart from Learn to Sail ([section 2](#2-what-terms-feed-and-how-they-line-up-with-camps)). The catalog has
  only the Clubspot camp, and offerings' own names, which carried "Spring", went in
  [cyc-seattle/platform#450](https://github.com/cyc-seattle/platform/pull/450).
- **(d) seasons:** a planned season in the plan, a catalog season made from it by Sync from plan, and a Clubspot camp
  linked to the catalog season later. `sessions.clubspot_camp_id` becomes `sessions.season_id`, and the camp link is
  `seasons.clubspot_camp_id`.
- **Labels** are put together from the program, the season and, where needed, the session: "J Pod · Spring", "K Pod ·
  Fall · Tuesdays & Wednesdays", "Guppies Sailing · Week 3". A camp's full name can't be put together the same way in
  most cases, since a season usually holds programs from more than one group ([section 3](#names)).
- **Still open:** where planned seasons live (recommended: each Program Plan), how a bonus names its part of the
  year (recommended: its own first and last day, so the Fall bonus keeps Boat charters), and five smaller questions
  ([section 5](#5-decisions-still-open)).

## Why the calendar says "Mar 1"

Sail Team names a plan offering by what tells it apart from the program's others (`numberedOfferings` in
`src/model/reports.ts`): its planned session's name if no two share one, else its old name's leftover words, else its
first day. J Pod's two planned sessions in "2026 re-planned for Fall" are both "Mondays & Wednesdays", the names of
its Spring and Fall Clubspot sessions. The old name fallback is gone with #450, so the label falls to the first day:
Mar 1 and Sep 1. L Pod is the same ("Tuesdays & Thursdays" twice). Each of those offerings is in a term, Spring or
Fall, but the label doesn't look at it.

## 1. The three levels, and where each lives today

| Level   | What it means to staff                                                                     | In the plan                                                                                                                                | In the catalog                                                              | In Clubspot                                               |
| ------- | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------- | --------------------------------------------------------- |
| Season  | Spring, Summer, Fall, Winter. Bonuses are paid per season, and the P&L is read by season.  | `plan_terms` in each Operations Plan (name, first and last day), and each plan offering's `term_id`. Each Financial Plan has its own copy. | Nothing. Only hinted at by the camp's name, and the website groups by camp. | Only in camp names ("2026 Spring Doublehanded Race Team") |
| Session | A dated slot sold in one camp: a camp week, a team's season, a regatta, a clinic weekend   | `plan_sessions` (name, dates), per Program Plan                                                                                            | `sessions` (name, dates, Clubspot camp, Clubspot session)                   | A session                                                 |
| Option  | A choice inside a slot: days of the week, weekends only, à la carte, one month of a summer | The same `plan_sessions` row, when it's planned at all                                                                                     | The same `sessions` row (model B, decided 2026-11-29)                       | A session, as Clubspot has no options                     |

### 2026, level by level

| Programs                                    | Season (plan term)                                                                | Session                                                                                                     | Options                                                                                                                                                                                                 |
| ------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summer camps (Guppies, Youth, Teen)         | Summer                                                                            | Week 1 … Week 10, Jun 22 – Aug 28, on "2026 Summer Sailing Camps"                                           | None                                                                                                                                                                                                    |
| J Pod                                       | Spring, Fall                                                                      | Spring Doublehanded (Mar 9 – May 21), Fall Doublehanded (Sep 8 – Nov 1), one camp each                      | One each, both called "Mondays & Wednesdays"                                                                                                                                                            |
| K Pod                                       | Spring, Fall                                                                      | The same two                                                                                                | Spring: one, "Tuesdays, Wednesdays or Thursdays". Fall: three, "Tuesdays & Thursdays", "Tuesdays & Wednesdays", "Wednesdays & Thursdays", same dates. The plan has one Fall row, "Tuesdays & Thursdays" |
| L Pod                                       | Spring, Fall                                                                      | The same two                                                                                                | "Tuesdays & Thursdays" each season; in Fall it shares that Clubspot session with K Pod                                                                                                                  |
| Singlehanded race teams (Opti, ILCA)        | Spring, Summer, Fall, Winter                                                      | One camp per season. Fall: Sep 7 – Nov 22                                                                   | Fall: "Full program" (7 classes), and for the regional teams "Weekends only" (Sep 19 – Nov 22) and "Weekdays, by the session" (Sep 7 – Nov 1). Winter: drop-ins                                         |
| Adult Learn to Sail                         | Spring, Summer, Fall: one camp, "2026 Adult Learn to Sail", covers all three      | Seven runs, such as "Weekdays, May 12th – 28th"                                                             | None. The plan planned it by month ("Weekends, May", "Weekdays, July")                                                                                                                                  |
| Regattas (Regatta Support, 420 Race Team)   | Summer, Fall                                                                      | Each regatta is a session in a team's camp, such as Pumpkin Bowl or JAM Regatta; a "3-Pack" spans Aug – Sep | The 3-Pack is a bundle option across three regattas. The plan planned Regatta Support by month                                                                                                          |
| Open Boating                                | Spring, Summer, Fall in the first 2026 plan (by month); not in the re-planned one | One, "Summer", May 12 – Oct 4, its own camp                                                                 | None                                                                                                                                                                                                    |
| Clinics (Opti and ILCA Performance Clinics) | Summer, and "Labor Day" in Fall                                                   | Clinic weekends and days on "2026 Summer High-performance programs", which runs into September              | "Full program", "Full week", single days of a five-day clinic                                                                                                                                           |
| ILCA Advanced                               | Summer                                                                            | Same camp                                                                                                   | "Full program", "June", "July", "August"                                                                                                                                                                |

What this shows:

- **Across program areas, a season holds sessions from several camps.** Fall 2026 has Fall Doublehanded, Fall
  Singlehanded, Adult Learn to Sail's September runs, the Labor Day clinics on the Summer High-performance camp, and
  Octoberfest on the Summer 420 camp. Within one area it's mostly one camp ([section 2](#2-what-terms-feed-and-how-they-line-up-with-camps)).
- **A camp can hold several seasons.** Adult Learn to Sail is one camp for Spring, Summer and Fall, because that's how
  its Clubspot camp was set up. The Winter Singlehanded camp starts with a Thanksgiving clinic in November.
- **A session is in one season.** No 2026 session needs two. The nearest is the 420 "3-Pack" (Aug 14 – Sep 13), which
  staff would put in Summer.
- **A season's dates aren't a fact.** Fall is Sep 8 – Nov 1 for the doublehanded teams and Sep 7 – Nov 22 for the
  singlehanded ones. The plans' terms guess: in every live 2026 plan, Spring is Mar 1 – Jun 30 and Summer is May 1 –
  Sep 30, so they overlap by two months. Two archived 2026 drafts end Fall on Nov 22 instead of Nov 30, and start
  Summer on Jun 6. The engine reads term dates only to sort terms (`compareTerms` in `src/planning/terms.ts`). No
  number depends on them.

## 2. What terms feed, and how they line up with camps

Read in platform's `src/planning/engine.ts`, `bonus.ts`, `terms.ts` and `stacks/backend/frozen-plans.cjs`, and
sail-team's `src/model/reports.ts`, `src/components/plans/reports/program-area-report.tsx`,
`src/components/plans/assumptions.tsx` and `src/directus/plan-inputs.ts`. The 2026 rows are from "2026 with winter
programming", the plan in force since Nov 18.

### Everything terms feed

| What                         | Where                                                                                                        | What it does with a term                                                                                                                                                                     |
| ---------------------------- | ------------------------------------------------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Program area report          | sail-team `program-area-report.tsx`, `byTermAndProgram`                                                      | Groups an area's offerings into rows by term, then program, with a subtotal row for each term. It's row groups, not P&L columns, and Sail Team adds them up itself from the offerings.       |
| Term P&L rows in the results | platform `engine.ts` `summarize`: `program_area_term` rows                                                   | One P&L row per program area and term. Each is inside one area. Sail Team doesn't read them: only its types and mocks name `program_area_term`.                                              |
| Bonuses by term              | platform `bonus.ts` `bookBonuses`; sail-team `assumptions.tsx` "Bonus amounts"                               | A bonus owner's bonus is worked out on each term's net separately, so a loss in one term doesn't lower another's. A bonus limited to one term (`plan_bonus_owners.term_id`) pays only on it. |
| Labels                       | sail-team `numberedOfferings`                                                                                | Not today; it's what the "Mar 1" fix would use.                                                                                                                                              |
| The Operations Plan's terms  | `plan_terms`; Data Studio views and policies (`default-views.ts`, `policies.ts`); sail-team `plan-inputs.ts` | The list of terms, with dates used only to sort.                                                                                                                                             |
| Frozen results               | `frozen-plans.cjs` `resultRows`                                                                              | A result row keeps its term's name and first day, so an old plan's results read without its rows.                                                                                            |
| A copy from another year     | `frozen-plans.cjs` `moveDates`                                                                               | Moves each term's dates by whole years.                                                                                                                                                      |

**Nothing adds up a term across program areas.** The engine's term rows are per area, and the Overview doesn't group
by term. The only thing that crosses areas is a bonus's base, which counts the owner's products wherever they are. In
2026 there's one bonus owner, the Performance Director, with a Fall bonus and a Winter bonus (in "2026 with winter
programming", "2026 re-planned for Fall - with bonus" and the 2027 draft). Its products are the singlehanded race
teams, Regatta Support, ILCA Regatta Support, Singlehanded Private Lessons, and Boat charters, which is in no program
area and no camp. Boat charters' "September" is in Fall, so it counts in the Fall bonus.

### Terms against camps, by program area

| Program area                 | Terms in the plan            | Clubspot camps its sessions are in                                                                                                         | Line up?                                                                                                                                                                                                                                                                  |
| ---------------------------- | ---------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summer                       | Summer                       | 2026 Summer Sailing Camps                                                                                                                  | Yes, one to one.                                                                                                                                                                                                                                                          |
| Doublehanded                 | Spring, Fall                 | 2026 Spring Doublehanded Race Team, 2026 Fall Doublehanded Race Team; also 2026 Summer 420 Race Team, which the plan in force doesn't plan | Yes, one to one. The 420 camp's Octoberfest (Sep 12 – 13) falls in Fall's dates on a summer camp.                                                                                                                                                                         |
| Singlehanded                 | Spring, Summer, Fall, Winter | Spring, Summer and Fall Singlehanded Race Teams; 2026 Summer High-performance programs; 2027 Winter Singlehanded Race Teams                | Mostly. Summer is two camps, the race teams and the high-performance programs. The Labor Day clinics (Sep 5 – 7, Fall in the plan) are on the summer high-performance camp. The Thanksgiving clinic and November private lessons are on the Winter camp, so Fall by date. |
| Learn to Sail                | Spring, Summer, Fall         | 2026 Adult Learn to Sail (May – Oct); 2026 Open Boating (May – Oct)                                                                        | No. Each camp runs through all three terms.                                                                                                                                                                                                                               |
| None (charters, merchandise) | Fall for charters; none      | None                                                                                                                                       | No camp.                                                                                                                                                                                                                                                                  |

No 2026 camp has programs from two program areas.

## 3. (d) seasons

A season is what a Clubspot camp has been: the programs sold together for part of a year, such as Doublehanded's
Spring or the summer camps' Summer. It's planned first, becomes an actual when the plan is synced, and gets its
Clubspot camp last.

```text
planned season (plan_seasons) → catalog season (seasons) → Clubspot camp (clubspot_camps)
      ↑ plan_season_id                ↑ season_id                 ↑ seasons.clubspot_camp_id
planned session (plan_sessions) → catalog session (sessions) → Clubspot session
```

### Fields and links

**`plan_seasons`** (new, `schemas/planning.yaml`), a plan row like `plan_sessions`:

| Field            | Type                                     | Note                                                            |
| ---------------- | ---------------------------------------- | --------------------------------------------------------------- |
| `id`, `plan_id`  |                                          | As every plan row                                               |
| `name`           | string, required                         | Short: "Spring", "Summer", "Fall", "Winter", "High-performance" |
| `sort`           | integer                                  | Its place in the year, for reports and the calendar             |
| `season_id`      | M2O `seasons`, nullable, restrict delete | The catalog season it became, written back by Sync from plan    |
| `copied_from_id` | uuid, no foreign key                     | The row it was copied from, as on `plan_sessions`               |

- `plan_sessions.plan_season_id`: M2O `plan_seasons`, required for a planned session in a Program Plan, in the same
  Financial Plan.
- No dates. A season runs from its first session's first day to its last session's last day. Term dates were guesses
  that overlapped ([section 1](#2026-level-by-level)), and nothing but sorting read them.
- No year. It's the Financial Plan's.
- `plan_terms`, `plan_offerings.term_id` and `plan_bonus_owners.term_id` go. A bonus's part of the year is
  [below](#bonuses).

**`seasons`** (new, catalog, `schemas/core.yaml`), the actual:

| Field              | Type                                                                                    | Note                                                                                               |
| ------------------ | --------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `id`               | uuid                                                                                    |                                                                                                    |
| `name`             | string, required                                                                        | "Spring"                                                                                           |
| `year`             | integer, required                                                                       | The Financial Plan's year. Winter 2026 runs Dec 2026 – Feb 2027, in Clubspot's "2027 Winter" camp. |
| `sort`             | integer                                                                                 |                                                                                                    |
| `clubspot_camp_id` | M2O `clubspot_camps`, nullable, unique, set null on delete, declared in `clubspot.yaml` | Its Clubspot camp, once Sync to Clubspot makes it or staff link it                                 |
| `sessions`         | O2M alias                                                                               |                                                                                                    |
| `archived_at`      | timestamp                                                                               | Soft delete                                                                                        |

- `sessions.season_id`: M2O `seasons`, required, restrict delete. It replaces `sessions.clubspot_camp_id` from
  [cyc-seattle/platform#452](https://github.com/cyc-seattle/platform/pull/452): a session's Clubspot camp is its
  season's.
- `catalog-rules.cjs` today gives a session linked to a Clubspot session that session's camp, refuses another
  (`cyc_session_camp`), and moves sessions when Clubspot moves a session to another camp (`cyc_follow_clubspot_camp`).
  Moved to seasons: a session's Clubspot session must be in its season's camp, and a season with no camp takes the
  camp of the first Clubspot session linked to one of its sessions. When Clubspot moves a session to another camp, the
  catalog session can't follow without changing season, so clubspot-sync reports it as a finding instead.

### Sync from plan

Still a reviewed difference, refused on a draft, applied by a Catalog Writer
([docs/planning-schema.md](https://github.com/cyc-seattle/platform/blob/main/docs/planning-schema.md), "The
plan-to-catalog sync"):

1. **Seasons.** Each planned season with no `season_id` is a make: name, year, sort. Planned seasons with the same
   name across the year's Financial Plans, linked by `copied_from_id`, make one, and the id is written back to each
   (`samePlannedRows`, as for sessions). If the catalog already has a live season with that name and year, and the
   placement in decision 1 allows, it links to it instead. A changed name shows as a change.
2. **Sessions**, as now, each made in its planned season's catalog season. The person applying no longer picks a
   Clubspot camp for each session (sail-team `plan-sync.ts` `context.camps`); a session's camp is its season's.
3. **Offerings**, as now.

### Clubspot

- **Sync to Clubspot** ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453), not scoped
  yet) makes a Clubspot camp for each catalog season with none, and writes `seasons.clubspot_camp_id`. Until it's
  built, staff make the camp in Clubspot and link it on the season.
- **clubspot-sync** reads camps as now. `session-names.ts` and `session-findings.ts` group a camp's sessions by
  `clubspot_camp_id`; they read it through the season.
- **Backfill.** Every catalog session has a camp today: all 216, per #430's step 9. One catalog season per Clubspot
  camp, 2024 to 2027, from a reviewed list with short names ("Spring", "Fall", "High-performance"), gives every
  session its season.

### Names

**Labels** put together the program, the season and the session. In the planning calendar, reports and Catalog →
Offerings:

- The program and the session, when the program is in one season that year: "Guppies Sailing · Week 3", "Open
  Boating · Summer".
- The program and the season, when it has one session in that season: "J Pod · Spring", "J Pod · Fall".
- All three otherwise: "K Pod · Fall · Tuesdays & Wednesdays", "Regatta Support · Fall · Pumpkin Bowl".

**A Clubspot camp's full name** ("2026 Spring Doublehanded Race Team") is what Sync to Clubspot would name a camp it
makes. A season holds several programs, so "season + program" doesn't give it. The nearest rule is the year, the
season, and the program group all its programs share. Against 2026's camps:

| Clubspot camp                         | Season                            | Its programs' groups                                                                       | Year + season + shared group                 | Matches? |
| ------------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------ | -------------------------------------------- | -------- |
| 2026 Spring Doublehanded Race Team    | Spring                            | J Pod, K Pod, L Pod, all in Doublehanded Race Team                                         | 2026 Spring Doublehanded Race Team           | Yes      |
| 2026 Fall Doublehanded Race Team      | Fall                              | The same                                                                                   | 2026 Fall Doublehanded Race Team             | Yes      |
| 2026 Summer 420 Race Team             | Summer                            | 420 Race Team                                                                              | 2026 Summer 420 Race Team                    | Yes      |
| 2026 Spring Singlehanded Race Teams   | Spring                            | Opti Race Team, ILCA Race Team, both in Junior Race Teams                                  | 2026 Spring Junior Race Teams                | No       |
| 2026 Fall Singlehanded Race Teams     | Fall                              | Opti and ILCA Race Teams; Regatta Support and Singlehanded Private Lessons are in no group | None shared                                  | No       |
| 2026 Summer Sailing Camps             | Summer                            | Guppies, Youth Sailing, Teen Sailing, all in Summer Camps                                  | 2026 Summer Summer Camps                     | No       |
| 2026 Summer High-performance programs | High-performance                  | Performance Clinics; ILCA Advanced, Regatta Support and private lessons in no group        | None shared                                  | No       |
| 2026 Adult Learn to Sail              | Spring, Summer, Fall (decision 3) | Adult Sailing Classes                                                                      | 2026 Spring Adult Sailing Classes            | No       |
| 2026 Open Boating                     | Summer                            | None                                                                                       | The program's name: 2026 Summer Open Boating | Close    |

Three of nine come out right. So a camp's full name needs a typed part (decision 6), or staff name the camp.

### The website

Today it groups a program's dates by Clubspot camp, headed by the camp's name, and shows an offering only in a camp it
reads (`programDates` in `src/lib/model.ts`). With seasons:

- It reads `seasons` (name, year, sort, `clubspot_camp_id`) and each session's `season_id`. The Website Build policy
  and `WEBSITE_CATALOG_READS` gain `seasons`; the snapshot's offering takes `clubspot_camp_id` from its season.
- It groups by season, headed "Spring 2026", since the program's page already names the program. Register, "opens
  on" and "closed" still come from the season's Clubspot camp and the class, as now.
- An offering still shows only once its season has a Clubspot camp, so plans never reach the public site before
  registration exists.

### Sail Team

- **Catalog → Offerings:** "Group by Camp" becomes "Group by Season" ("Fall 2026", with its Clubspot camp's name and
  link). Each row's label as above.
- **Clubspot → Camps** stays Clubspot's own list, with a column for the catalog season each camp is linked to, and a
  warning for a camp no season links.
- **Sync from plan's review** shows season makes first, and stops asking for a camp per session.
- **Plans:** the program area report groups by planned season where it grouped by term. The calendar labels as above.
  The Operations Plan's Terms go.

### Bonuses

A bonus by term is worked out on that term's net alone. The one in 2026 and the 2027 draft is the Performance
Director's, with a Fall bonus and a Winter bonus, on the singlehanded teams, Regatta Support, ILCA Regatta Support,
Singlehanded Private Lessons, and Boat charters. Boat charters is in the Operations Plan, in no program area, and its
"September" is in no Clubspot camp.

- If planned seasons are per Program Plan (decision 1), the Fall bonus can't name one season: Singlehanded's Fall and
  Boat charters' September are in different plans.
- So a bonus names its own first and last day, and counts each offering whose planned session starts in them. Fall,
  Sep 1 – Nov 30, gives the same base as the Fall term, Boat charters included. A bonus's period is part of the job,
  not of the calendar, so it belongs on the bonus (decision 2).
- The results' term columns (`term_id`, `term_name`, `term_starts_on` on `plan_result_pnl` and
  `plan_result_bonuses`) become the bonus's period on bonus rows, and the planned season on P&L rows, or the term P&L
  rows go, since Sail Team doesn't read them.

### A copy from another year

`copyParent` copies `plan_seasons` like any row and remaps `plan_season_id`. A copy for the same year keeps
`season_id`; one from another year clears it, so Sync from plan makes next year's seasons. Seasons have no dates or
year, so nothing moves (`moveDates` loses its `plan_terms` case). A bonus's first and last day move by whole years.
It still makes no catalog rows, so any Plan Admin can start one.

### Frozen 2026 plans

"2026 as originally planned" and "2026 re-planned for Fall" hold terms and term links. Moving them adds planned
seasons, sets each planned session's season, and drops terms, which only a Plan Admin turning each back into a draft
and freezing it again allows ([cyc-seattle/platform#415](https://github.com/cyc-seattle/platform/issues/415)). Their
totals come out the same. Their report groups change where a term was two seasons, such as Singlehanded's Summer,
or one season ran through several terms, such as Adult Learn to Sail. Each planned season's `season_id` is set to the
backfilled catalog season for its Clubspot camp, so Sync from plan doesn't make 2026's seasons again.

### Migration, in dependency order

1. Schema: add `seasons`, nullable `sessions.season_id`, `plan_seasons`, nullable `plan_sessions.plan_season_id`, and
   the bonus's first and last day.
2. Backfill catalog seasons, one per Clubspot camp, from a reviewed list, and set every session's `season_id`.
3. Make planned seasons in every Financial Plan from a reviewed list: one per catalog season its planned sessions
   reach, plus a place for each planned session with no actual, such as Adult Learn to Sail's "Weekends, May", Regatta
   Support's "October" (Fall) and the Opti clinics' "Labor Day" (High-performance). Frozen plans are turned back into
   drafts for it and frozen again. Bonuses limited to a term take its dates.
4. Switch readers: the engine and results, Sync from plan, clubspot-sync and `catalog-rules.cjs`, Sail Team, the
   website, Data Studio views and policies.
5. Make `season_id` and `plan_season_id` required; drop `sessions.clubspot_camp_id`, `plan_terms`,
   `plan_offerings.term_id` and `plan_bonus_owners.term_id`. The published package's types change, so it's a
   breaking release.

## 4. What was decided against

- **(a) Keep `plan_terms`, labels from the term.** Two groupings that mostly say the same thing, and the catalog has
  none of its own.
- **(b) One shared list of seasons across program areas.** It was the first recommendation. It survives as decision
  1's second option: planned seasons in the Operations Plan.
- **(c) Split sessions into a season window and options (model A).** Fixes only K Pod's three repeated Fall dates,
  and redoes #430.
- **(d) as first written, planned camps linked to Clubspot camps by Sync from plan.** Sync from plan runs before the
  camp exists, so the catalog needs its own season; and "camp" isn't a word for adult classes.

## 5. Decisions still open

1. **Where do planned seasons live?**
   - In each Program Plan, beside its planned sessions. Each is one catalog season and one Clubspot camp, as no 2026
     camp has programs from two program areas. Doublehanded's Fall and Singlehanded's Fall are two seasons, as they
     are two camps today. _Recommended._
   - In the Operations Plan, one list every Program Plan shares, as terms are. Then a catalog season such as "Fall
     2026" holds every area's Fall sessions, so it's one Clubspot camp for the Doublehanded and Singlehanded teams
     and Adult Learn to Sail together, unlike any 2026 camp. Keeping a camp per area would take a catalog season per
     planned season and area, which brings the area back into the season. It does let the Fall bonus name Fall.
2. **How does a bonus limited to part of the year say which part?**
   - Its own first and last day; it counts each offering whose planned session starts in them. The Fall bonus keeps
     Boat charters. _Recommended._
   - It names planned seasons. With seasons per Program Plan, Boat charters (in the Operations Plan) drops out of the
     Fall bonus unless the Operations Plan gets seasons too.
   - No limit: a bonus is on the year. The Fall and Winter bonuses become one, and a loss in one lowers the other.
3. **Adult Learn to Sail: one season or three?**
   - Spring, Summer and Fall, as staff think of it. Sync to Clubspot, or staff, would then make three Clubspot camps a
     year, so sailors see three registration pages, and labels read "Adult Learn to Sail · Spring · Weekdays, May 12th – 28th".
     _Recommended,_ since the one camp was only how Clubspot was set up.
   - One season for the year, as its camp is now. It needs a short name that isn't a time of year, such as "Classes",
     and labels read "Adult Learn to Sail · Weekdays, May 12th – 28th".
4. **Singlehanded's summer: one season or two?**
   - Two, as Clubspot has them: "Summer" for the race teams and "High-performance" for the clinics, ILCA Advanced and
     its regattas. _Recommended_, as families sign up for them apart.
   - One "Summer", so one Clubspot camp for both.
5. **Must every catalog session be in a season?**
   - Yes, after the backfill. A session staff add in Clubspot mid-season, such as a private lesson, goes in its
     camp's season. _Recommended._
   - No; one in no season has no Clubspot camp, so the website doesn't show it.
6. **What's a Clubspot camp's full name, for Sync to Clubspot?**
   - A second, longer name on the planned season ("Singlehanded Race Teams"), copied every year, which Sync to Clubspot
     puts after the year and the season's name: "2027 Fall Singlehanded Race Teams". _Recommended._
   - Put together from the year, the season and the group its programs share; right for three of 2026's nine camps
     ([Names](#names)).
   - Staff name the camp in Clubspot; Sync to Clubspot only fills a camp they made. This belongs to #453's scoping
     either way.
7. **How do the frozen 2026 plans move off terms?**
   - A Plan Admin turns each back into a draft, the migration moves it, and each is frozen again, as decision 9 of
     #430 did for the repoints. Totals come out the same. _Recommended._
   - A reviewed one-off migration changes the frozen rows in place, as `cyc0022` did once. Faster, but it breaks the
     "frozen never changes" rule again.
