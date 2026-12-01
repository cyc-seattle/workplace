---
tags: [research, planning, catalog, sessions, terms]
---

# Terms, sessions and options

For [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430), after the maintainer found on
2026-11-30 that the planning calendar shows J Pod's 2026 offerings as "Mar 1" and "Sep 1" instead of "Spring" and
"Fall".

Read on 2026-11-30: platform `main` at `84cc17ca`
([cyc-seattle/platform#454](https://github.com/cyc-seattle/platform/pull/454)), its `docs/planning-schema.md`,
`schemas/core.yaml`, `schemas/planning.yaml`, `src/planning/` and `stacks/backend/` (`frozen-plans.cjs`,
`catalog-rules.cjs`); sail-team `main` at `40e66072`; csc-website `main` (`src/lib/model.ts`);
[2026-11-29-catalog-sessions.md](2026-11-29-catalog-sessions.md) and
[2026-11-30-plan-vs-catalog.md](2026-11-30-plan-vs-catalog.md); and prod's terms, planned and catalog offerings and
sessions, program groups and Clubspot camps, read through Directus. Nothing was written to prod.

**Status:** decided by the maintainer on 2026-11-30, after four drafts of this note ([section 4](#4-considered)), and
recorded on [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430). Nothing is left open here ([section 5](#5-decisions)).

> "Let's keep 'Term' as a named date range, used as an optional grouping of offerings. They should be setup in a
> year's operations plan, synced to the catalog."

Then: "it might be simpler if terms be named with the year '2026 Spring' and required, thus a full year term would
just be '2026'", and finally: "the data model should be a term has a (possibly empty) name without the year." On the
per-program seasons of an earlier draft: "I still don't like season being this thing that is different per program -
that doesn't match a calendar at all."

## The answer in short

- **A term is a year, an optional name, and a first and last day,** set in a year's Operations Plan. It's shown as
  "2026 Spring", or "2026" for the term with no name, which covers the whole year. Winter, Dec 2026 – Feb 2027, is
  "2026 Winter".
- **Every offering is in exactly one term,** planned and catalog alike. Merchandise, and Adult Learn to Sail's 2026
  runs, go in "2026".
- **Sync from plan makes catalog terms** from the plan's, before sessions and offerings.
- **Full names and labels are put together** from the term and the program: "2026 Spring J Pod" in full, "J Pod ·
  Spring" where the year is already on the page.
- **Bonuses by term keep working:** Boat charters' September is in "2026 Fall", so it's in the Performance Director's
  Fall bonus.
- **`sessions.clubspot_camp_id`** from [cyc-seattle/platform#452](https://github.com/cyc-seattle/platform/pull/452)
  stays, as the camp a session is really sold in. How camps are named, and which offerings share one, is decided with
  Sync to Clubspot ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)), not here.
- A draft issue for building it is in [section 6](#6-draft-issue).

## Why the calendar says "Mar 1"

Sail Team names a plan offering by what tells it apart from the program's others (`numberedOfferings` in
`src/model/reports.ts`): its planned session's name if no two share one, else its old name's leftover words, else its
first day. J Pod's two planned sessions in "2026 re-planned for Fall" are both "Mondays & Wednesdays", the names of
its Spring and Fall Clubspot sessions. The old name fallback is gone with [cyc-seattle/platform#450](https://github.com/cyc-seattle/platform/pull/450), so the label falls to the first day:
Mar 1 and Sep 1. L Pod is the same ("Tuesdays & Thursdays" twice). Each of those offerings is in a term, Spring or
Fall, but the label doesn't look at it.

## 1. 2026, program by program

Where each program's 2026 offerings sit today. "Term" is the term in the plans in force.

| Programs                                    | Term                                                                              | Session                                                                                                     | Options                                                                                                                                                                                                 |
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

## 2. What terms feed, and how they line up with camps

Read in platform's `src/planning/engine.ts`, `bonus.ts`, `terms.ts` and `stacks/backend/frozen-plans.cjs`, and
sail-team's `src/model/reports.ts`, `src/components/plans/reports/program-area-report.tsx`,
`src/components/plans/assumptions.tsx` and `src/directus/plan-inputs.ts`. The 2026 rows are from "2026 with winter
programming", the plan in force since Nov 18.

### Everything terms feed today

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

## 3. Terms

### A term

A term is a **year**, an optional **name** without the year, and a **first and last day**:

| Shown as      | Year | Name   | First and last day         |
| ------------- | ---- | ------ | -------------------------- |
| "2026 Spring" | 2026 | Spring | Mar 1 – Jun 30, 2026       |
| "2026 Fall"   | 2026 | Fall   | Sep 1 – Nov 30, 2026       |
| "2026 Winter" | 2026 | Winter | Dec 1, 2026 – Feb 28, 2027 |
| "2026"        | 2026 | none   | Jan 1 – Dec 31, 2026       |

- Terms are the same for every program, as a calendar is.
- A year has at most one term with no name, the year term, and each name once.
- The dates don't limit which offerings a term holds, and the year term overlaps the others by design. The engine
  sorts terms by first day, and warns about a planned session that starts outside its offering's term, except in the
  year term.

### In the plan

`plan_terms` stays in each Financial Plan's Operations Plan, as now:

- `name` becomes optional and never holds the year. Today's names, "Spring", "Summer", "Fall", "Winter", already fit.
  The year is the Financial Plan's.
- `term_id` (new): M2O catalog `terms`, nullable, the catalog term it became, written back by Sync from plan.
- `plan_offerings.term_id` becomes required, in Program Plans and the Operations Plan alike.

Each Financial Plan keeps its own copy, so two drafts can try different terms. A plan term finds its catalog term by
year and name: "Fall" in any of 2026's Financial Plans is the catalog's "2026 Fall". Only the plan in force is synced,
so its dates are the catalog's.

The two 2026 Financial Plans whose Fall ends Nov 22, not Nov 30, are archived drafts: "2026 Financial Plan (draft,
re-created Nov 10)" and "2026 with the conflicts caught (old, archived)". Sync from plan never reads them, so they
keep their dates.

### In the catalog

`terms` (new, `schemas/core.yaml`):

| Field         | Type              | Note                              |
| ------------- | ----------------- | --------------------------------- |
| `id`          | uuid              |                                   |
| `year`        | integer, required | 2026                              |
| `name`        | string, optional  | "Spring"; empty for the year term |
| `starts_on`   | date, required    | From the plan in force            |
| `ends_on`     | date, required    |                                   |
| `offerings`   | O2M alias         |                                   |
| `archived_at` | timestamp         | Soft delete                       |

- `offerings.term_id`: M2O `terms`, required once backfilled, restrict delete. It's on the offering, not the session.
- Directus can't make year and name unique together, so a catalog rule refuses a second term with the same year and
  name, as other catalog rules do.
- The table is `terms`. Crew's `crew_terms` (who holds a position, and when) is unrelated and keeps its name.

### Sync from plan

Still a reviewed difference, refused on a draft, applied by a Catalog Writer:

1. **Terms first.** A plan term the catalog lacks, by year and name, is a make, with its dates. One the catalog has
   with other dates shows the dates as a change. Applying writes the catalog term's id back to the plan term with that
   name in every Financial Plan for the year, which the frozen-plans rules allow as they allow `session_id` and
   `offering_id`.
2. **Sessions**, as now.
3. **Offerings**, as now, plus the term: an offering made takes its plan offering's term's catalog term, and an
   offering whose term differs shows it as a change.

Offerings are only made by Sync from plan now (Sail Team doesn't edit offerings, per [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430)'s step 9), so every new
catalog offering has a term.

### Names and labels

**A full name** is the term, the program, and the session where the program has more than one offering in that term:

| Offering                       | Full name                                            | Label, where the year is on the page            |
| ------------------------------ | ---------------------------------------------------- | ----------------------------------------------- |
| J Pod, Spring                  | 2026 Spring J Pod                                    | J Pod · Spring                                  |
| J Pod, Fall                    | 2026 Fall J Pod                                      | J Pod · Fall                                    |
| K Pod's three Fall day options | 2026 Fall K Pod · Tuesdays & Wednesdays, and so on   | K Pod · Fall · Tuesdays & Wednesdays            |
| Guppies Sailing, Week 3        | 2026 Summer Guppies Sailing · Week 3                 | Guppies Sailing · Week 3                        |
| Adult Learn to Sail, one run   | 2026 Adult Learn to Sail · Weekdays, May 12th - 28th | Adult Learn to Sail · Weekdays, May 12th - 28th |
| Opti Race Team, Winter         | 2026 Winter Opti Race Team                           | Opti Race Team · Winter                         |
| Merchandise                    | 2026 Merchandise                                     | Merchandise                                     |

**A label** drops the year, and drops the term's name when it has none or when every one of the program's offerings
that year is in it (Guppies Sailing is all Summer). Labels are used in the planning calendar, plan reports, and
Catalog → Offerings. Full names are used where no year is on the page, such as the engine's warnings and Sync from
plan's review.

### What stays out of this work

- **Clubspot camps.** `sessions.clubspot_camp_id` stays as [cyc-seattle/platform#452](https://github.com/cyc-seattle/platform/pull/452) made it: the camp a session is really sold in, from
  its Clubspot session, or picked when Sync from plan makes the session. A term doesn't replace it. How Sync to
  Clubspot ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)) names a camp, and which
  offerings share one, is decided there. A term's name was found to make most camps' names only with program group
  changes, which the maintainer declined.
- **Program groups** don't change.
- **The website** doesn't change. It groups a program's dates by Clubspot camp, as now.

### Sail Team

- **Plans:** reports group by term as now, shown "Spring" and the like, with no "No term" group. The calendar uses the
  labels above. The Operations Plan's terms show a year term with no name.
- **Catalog → Offerings:** a Term column, and Group by Term beside Camp, Program and Session.
- **Sync from plan's review** shows term makes and changes first.

### Bonuses

Unchanged. A bonus by term is worked out on that term's net alone. The Performance Director's Fall bonus, in "2026
with winter programming", "2026 re-planned for Fall - with bonus" and the 2027 draft, names "Fall". Its products
include Boat charters, whose September is in the Operations Plan in "2026 Fall", so it counts, as it does today. A
bonus with no term still pays on the whole year; one limited to the year term counts only the offerings in it, such as
Merchandise.

### A copy from another year

As now: `copyParent` copies the terms, and `moveDates` moves their dates by whole years. A term's year is the new
Financial Plan's, and its name doesn't change, so "2026 Spring" becomes "2027 Spring" with nothing renamed. `term_id`
is cleared, so Sync from plan makes next year's catalog terms; a copy for the same year keeps it. It still makes no
catalog rows.

### Frozen 2026 plans

"2026 as originally planned" and "2026 re-planned for Fall" already have terms, and every offering but Merchandise is
in one. Each needs a year term, with Merchandise and Adult Learn to Sail's runs moved into it. A frozen plan refuses
that, so a Plan Admin turns each back into a draft, the migration changes it, and it's frozen again
([cyc-seattle/platform#415](https://github.com/cyc-seattle/platform/issues/415)). Totals come out the same; Learn to
Sail's P&L by term changes, since its runs are no longer split across Spring, Summer and Fall. Writing `term_id` back
afterwards needs no unfreezing.

### Migration, in dependency order

1. **Schema:** catalog `terms` (year, optional name, dates), nullable `offerings.term_id`, `plan_terms.term_id`, and
   `plan_terms.name` optional.
2. **Plans:** add a year term (Jan 1 – Dec 31) to every Financial Plan's Operations Plan that lacks one, and move into
   it each offering in no term (Merchandise) and, in 2026's Financial Plans, Adult Learn to Sail's offerings. Frozen
   plans are turned back into drafts for it and frozen again.
3. **Catalog backfill:** a catalog term for each term of each year's plan in force, with its dates, and each catalog
   offering's term from the plan offering that links to it. Offerings no plan links, such as 2024 and 2025's, go in
   their year's term ("2024", "2025").
4. **Readers and writers:** Sync from plan, the copy, the engine's warning and naming, Sail Team's labels, reports and
   Catalog → Offerings, the Data Studio views and policies.
5. **Required:** make `plan_offerings.term_id` and `offerings.term_id` required. The published package's types change,
   so it's a breaking release.

## 4. Considered

- **Keep `plan_terms` as they were, labels from the term.** The decided model is this plus catalog terms, a year term
  and a required term.
- **One shared list of seasons, with no dates or year.** Replaced by terms with dates and a year.
- **Split sessions into a season window and options (model A).** Fixed only K Pod's repeated Fall dates, and redid
  [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430).
- **Camps, then seasons per program area,** each one Clubspot camp. Sync from plan runs before a camp exists, adults
  don't go to camps, and a season that differs per program "doesn't match a calendar at all."
- **The year in a term's name** ("2026 Spring" typed as the name). The year is its own field instead, so copies
  rename nothing.
- **Camp names put together from the term and a program group.** Right for 5 of 2026's 11 camps without new program
  groups; moved to [cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453).

## 5. Decisions

All answered by the maintainer on 2026-11-30, and recorded on [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430):

1. Labels drop the year: "J Pod · Spring". A term is a year, an optional name without the year, and a first and last
   day, shown "2026 Spring" or "2026".
2. Camp names, and which offerings share a camp, are decided with Sync to Clubspot ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)), not here.
3. Program groups don't change.
4. (With 2.)
5. Dec 2026 – Feb 2027 is "2026 Winter".
6. The engine warns about a planned session outside its term's dates, never for the year term.
7. Frozen plans are turned back into drafts, migrated, and frozen again.
8. Adult Learn to Sail's 2026 runs move to the year term, "2026".

## 6. Draft issue

For cyc-seattle/platform, with sail-team PRs alongside.

**Title:** Terms on every offering, in the plan and the catalog

```markdown
Part of [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430).

The planning calendar shows J Pod's 2026 offerings as "Mar 1" and "Sep 1": its Spring and Fall sessions are both
"Mondays & Wednesdays", and offerings lost the names that said "Spring" in
[cyc-seattle/platform#450](https://github.com/cyc-seattle/platform/pull/450). Putting every offering in a term fixes
it.

## What a term is

A term is a year, an optional name without the year, and a first and last day, set in the year's Operations Plan. It
reads "2026 Spring", or "2026" for the term with no name, which covers the whole year. Winter, Dec 2026 – Feb 2027, is
"2026 Winter". Terms are the same for every program. Every offering is in exactly one term, in the plan and in the
catalog.

## Plan

- `plan_terms.name` becomes optional and never holds the year; the year is the Financial Plan's. Each Operations Plan
  has at most one term with no name, and each name once.
- Add a year term (Jan 1 – Dec 31) to every Operations Plan that lacks one. Move Merchandise into it, and in 2026's
  Financial Plans, Adult Learn to Sail's runs.
- `plan_offerings.term_id` becomes required.
- `plan_terms.term_id`: the catalog term it became, which Sync from plan writes back to the term with that name in
  every Financial Plan for the year.
- A copy from another year moves term dates by whole years, as now, and clears `term_id`.
- The engine warns about a planned session that starts outside its offering's term, except in the year term.
- The two frozen 2026 plans are turned back into drafts, changed, and frozen again. Their totals stay the same.

## Catalog

- New `terms`: year, optional name, first day, last day, `archived_at`. A catalog rule refuses two terms with the same
  year and name.
- `offerings.term_id`, required once backfilled.
- Backfill: catalog terms from each year's plan in force, each offering's term from the plan offering that links to
  it, and year terms ("2024", "2025") for older offerings.
- `sessions.clubspot_camp_id` doesn't change.

## Sync from plan

- Makes the plan's missing catalog terms first, and shows changed dates.
- Gives each offering it makes its term, and shows an offering whose term differs.

## Names

- A full name is the term, the program, and the session where the program has more than one offering in that term:
  "2026 Spring J Pod", "2026 Fall K Pod · Tuesdays & Wednesdays", "2026 Merchandise".
- A label leaves out the year, and the term's name when it has none or holds all of the program's offerings that
  year: "J Pod · Spring", "K Pod · Fall · Tuesdays & Wednesdays", "Guppies Sailing · Week 3".

## Sail Team

- Plan reports group by term, with no "No term" group, and the calendar uses the labels above.
- Catalog → Offerings gets a Term column and Group by Term.
- Sync from plan's review shows term changes first.

## Not in this work

- How camps are named, and which offerings share one:
  [cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453).
- Program groups and the website don't change.
- Bonuses by term work as now. The Performance Director's Fall bonus holds Boat charters' September, which is in
  "2026 Fall".
```
