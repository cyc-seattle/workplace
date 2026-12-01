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

**Status:** decided by the maintainer on 2026-11-30, after three earlier drafts of this note
([section 4](#4-considered)):

> "Let's keep 'Term' as a named date range, used as an optional grouping of offerings. They should be setup in a
> year's operations plan, synced to the catalog. When set, they help create the full name of a camp or offering (eg
> '2026 Spring Doublehanded Race Team' or '2026 Spring J Pod'), when not set, the year suffices ('2026 Adult Learn to
> Sail')."

Then, amended: "it might be simpler if terms be named with the year '2026 Spring' and required, thus a full year term
would just be '2026'." And on the per-program seasons of the previous draft: "I still don't like season being this
thing that is different per program - that doesn't match a calendar at all."

So:

- A **term** is a named date range in a year's Operations Plan, such as "2026 Spring", Mar 1 – Jun 30. Its name
  includes its year. A term for the whole year is named just "2026".
- **Every offering is in exactly one term,** planned and catalog alike.
- **Sync from plan makes catalog terms** from the plan's, as it makes sessions and offerings.
- **Full names are put together:** an offering's is its term's name and its program's ("2026 Spring J Pod", "2026
  Adult Learn to Sail"); a Clubspot camp's is its term's name and its programs' group ("2026 Spring Doublehanded Race
  Team").
- The same terms hold for every program, as a calendar does.

## The answer in short

- Terms stay where they are, in each Financial Plan's Operations Plan, and get the year in their names. Today's
  "Spring" becomes "2026 Spring", and Merchandise, the only 2026 offering in no term, goes in a new "2026" term.
- The catalog gets `terms` (name, first and last day) and a required `offerings.term_id`. Sync from plan makes them.
- Labels drop the year the page already shows: "J Pod · Spring", "K Pod · Fall · Tuesdays & Wednesdays", "Guppies
  Sailing · Week 3" (recommended; [section 5](#5-still-open)).
- Bonuses keep working by term, unchanged: Boat charters' September is in "2026 Fall", so it's in the Fall bonus.
- `sessions.clubspot_camp_id`, from [cyc-seattle/platform#452](https://github.com/cyc-seattle/platform/pull/452),
  stays: it's the Clubspot camp a session is really sold in.
- Assembled camp names match five of 2026's eleven Clubspot camps as program groups stand. The singlehanded camps,
  the summer camps and the high-performance camp need program group changes or a rule
  ([Camp names](#camp-names)).
- A draft issue for building it is at the end ([section 6](#6-draft-issue)).

## Why the calendar says "Mar 1"

Sail Team names a plan offering by what tells it apart from the program's others (`numberedOfferings` in
`src/model/reports.ts`): its planned session's name if no two share one, else its old name's leftover words, else its
first day. J Pod's two planned sessions in "2026 re-planned for Fall" are both "Mondays & Wednesdays", the names of
its Spring and Fall Clubspot sessions. The old name fallback is gone with #450, so the label falls to the first day:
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

### In the plan

`plan_terms` stays in each Financial Plan's Operations Plan, as now, with three changes:

- **The name includes the year:** "2026 Spring", "2026 Fall", "2026-2027 Winter", or "2026" for the whole year. Each
  name is used once in an Operations Plan.
- **`term_id`** (new): M2O catalog `terms`, nullable, the catalog term it became, written back by Sync from plan.
- **Every plan offering has a term:** `plan_offerings.term_id` becomes required, in Program Plans and the Operations
  Plan alike. Merchandise ("All year") goes in "2026".

A term's first and last day stay. The engine sorts by them, the year term "2026" first. They don't limit which
offerings a term holds, and "2026" overlaps every other term by design. A warning for a planned session that starts
outside its term's dates is decision 6.

**Each Financial Plan keeps its own copy,** since every Financial Plan has its own Operations Plan, and two drafts can
try different terms. Since term names now carry the year, a plan term finds its catalog term by name: "2026 Fall" in
any of 2026's Financial Plans is the catalog's "2026 Fall". Only the plan in force is synced, so its dates are the
catalog's.

**The 2026 Financial Plans whose Fall differs** are the two archived drafts, "2026 Financial Plan (draft, re-created
Nov 10)" and "2026 with the conflicts caught (old, archived)": Fall ends Nov 22 there and Nov 30 in every live plan
(they also start Spring on Mar 9 and run Summer Jun 6 – Aug 28). Sync from plan never reads an archived draft, so they
only get renamed with the rest, and keep their dates.

### In the catalog

**`terms`** (new, `schemas/core.yaml`):

| Field         | Type                     | Note                   |
| ------------- | ------------------------ | ---------------------- |
| `id`          | uuid                     |                        |
| `name`        | string, required, unique | "2026 Spring", "2026"  |
| `starts_on`   | date, required           | From the plan in force |
| `ends_on`     | date, required           |                        |
| `offerings`   | O2M alias                |                        |
| `archived_at` | timestamp                | Soft delete            |

- **`offerings.term_id`**: M2O `terms`, required once backfilled, restrict delete.
- It's on the offering, not the session, as the maintainer put it: a session's offerings normally share a term, but
  nothing needs them to.
- The table is `terms`; Crew's `crew_terms` (who holds a position, and when) is unrelated and keeps its name.

### Sync from plan

Still a reviewed difference, refused on a draft, applied by a Catalog Writer
([docs/planning-schema.md](https://github.com/cyc-seattle/platform/blob/main/docs/planning-schema.md), "The
plan-to-catalog sync"):

1. **Terms first.** A plan term whose name the catalog lacks is a make, with its dates. One the catalog has with other
   dates shows the dates as a change. Applying writes the catalog term's id back to the plan term of that name in
   every Financial Plan for the year, as it does for sessions; the frozen-plans rules allow that one field, as they
   allow `session_id` and `offering_id`.
2. **Sessions**, as now.
3. **Offerings**, as now, plus the term: an offering made takes its plan offering's term's catalog term, and an
   offering whose term differs shows it as a change.

Offerings are made only by Sync from plan now (Sail Team doesn't edit offerings, per #430's step 9), so every new
catalog offering has a term.

### `sessions.clubspot_camp_id`

It stays as [cyc-seattle/platform#452](https://github.com/cyc-seattle/platform/pull/452) made it: the Clubspot camp a
session is really sold in, taken from its Clubspot session (`catalog-rules.cjs`), or picked when Sync from plan makes
the session. A term doesn't replace it. A term is a range of dates, the same for every program, and a camp is a
registration page, which Clubspot groups however staff set it up. When Sync to Clubspot
([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)) makes a camp, it writes it here.

### Names

**An offering's full name** is its term's name and its program's name: "2026 Spring J Pod", "2026 Fall Opti Race
Team", "2026 Adult Learn to Sail", "2026 Merchandise". Where a program has several offerings in one term, the session
follows: "2026 Fall K Pod · Tuesdays & Wednesdays", "2026 Summer Guppies Sailing · Week 3".

**Labels** in the planning calendar, reports and Catalog → Offerings, where the year is already on the page (the
recommendation in decision 1):

| Offering                       | Full name                                            | Label                                           |
| ------------------------------ | ---------------------------------------------------- | ----------------------------------------------- |
| J Pod, Spring                  | 2026 Spring J Pod                                    | J Pod · Spring                                  |
| J Pod, Fall                    | 2026 Fall J Pod                                      | J Pod · Fall                                    |
| K Pod's three Fall day options | 2026 Fall K Pod · Tuesdays & Wednesdays …            | K Pod · Fall · Tuesdays & Wednesdays, and so on |
| Guppies Sailing, Week 3        | 2026 Summer Guppies Sailing · Week 3                 | Guppies Sailing · Week 3                        |
| Adult Learn to Sail, one run   | 2026 Adult Learn to Sail · Weekdays, May 12th - 28th | Adult Learn to Sail · Weekdays, May 12th - 28th |
| Opti Race Team, Winter         | 2026-2027 Winter Opti Race Team                      | Opti Race Team · Winter                         |

The rule: the program; then the term, less the plan's year, unless it's the year term or every one of the program's
offerings is in it; then the session, if the program has more than one offering in that term.

### Camp names

**A Clubspot camp's full name** is its term's name and the group its programs share. Sync to Clubspot names a camp
it makes this way. Against 2026's eleven live Clubspot camps, as program groups stand today (terms as the plans in
force have them, renamed):

| Clubspot camp today                   | Term                                                 | Its programs' groups                                                                                           | Put together                       | Same?                                   |
| ------------------------------------- | ---------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | ---------------------------------- | --------------------------------------- |
| 2026 Spring Doublehanded Race Team    | 2026 Spring                                          | J, K and L Pod, all in Doublehanded Race Team                                                                  | 2026 Spring Doublehanded Race Team | Yes                                     |
| 2026 Fall Doublehanded Race Team      | 2026 Fall                                            | The same                                                                                                       | 2026 Fall Doublehanded Race Team   | Yes                                     |
| 2026 Summer 420 Race Team             | 2026 Summer                                          | 420 Race Team                                                                                                  | 2026 Summer 420 Race Team          | Yes                                     |
| 2026 Adult Learn to Sail              | 2026, if its runs move to the year term              | One program, in Adult Sailing Classes                                                                          | 2026 Adult Learn to Sail           | Yes, by the program's name (decision 2) |
| 2026 Open Boating                     | 2026                                                 | One program, in no group                                                                                       | 2026 Open Boating                  | Yes, by the program's name              |
| 2026 Spring Singlehanded Race Teams   | 2026 Spring                                          | Opti Race Team and ILCA Race Team, which share only Junior Race Teams (which holds Doublehanded Race Team too) | 2026 Spring Junior Race Teams      | No                                      |
| 2026 Summer Singlehanded Race Teams   | 2026 Summer                                          | Opti and ILCA Race Teams; Regatta Support is in no group                                                       | None shared                        | No                                      |
| 2026 Fall Singlehanded Race Teams     | 2026 Fall                                            | Opti and ILCA Race Teams; Regatta Support and Singlehanded Private Lessons are in no group                     | None shared                        | No                                      |
| 2027 Winter Singlehanded Race Teams   | 2026-2027 Winter                                     | As Fall                                                                                                        | None shared                        | No, and the year differs                |
| 2026 Summer Sailing Camps             | 2026 Summer                                          | Guppies, Youth Sailing and Teen Sailing, all in Summer Camps                                                   | 2026 Summer Summer Camps           | No                                      |
| 2026 Summer High-performance programs | 2026 Summer, and 2026 Fall for the Labor Day clinics | Performance Clinics; ILCA Advanced, Regatta Support and private lessons in no group                            | None shared, and two terms         | No                                      |

Five of eleven. What it would take for the rest (decision 3):

- **Singlehanded:** a new group, Singlehanded Race Teams, under Junior Race Teams, holding Opti Race Team, ILCA Race
  Team, Regatta Support and Singlehanded Private Lessons. That gives "2026 Spring Singlehanded Race Teams" and the
  Summer, Fall and Winter ones.
- **High-performance:** a new group, High-performance Programs, holding Performance Clinics and ILCA Advanced. A
  program is in one group at most, so Regatta Support and private lessons can't be in both, and the WIND Regatta and
  June private lessons would be sold in the Summer Singlehanded camp instead. The Labor Day clinics go in "2026
  Summer" with the rest of the camp.
- **Summer camps:** "2026 Summer Summer Camps" repeats the term. Either a camp name skips a word its term already
  says ("2026 Summer Camps"), or the group is renamed Sailing Camps ("2026 Summer Sailing Camps"), which also renames
  the website's home page card.

Which offerings go in one camp is Sync to Clubspot's to scope (#453). The name rule only works if a camp holds one
term and one group, so it implies Sync to Clubspot makes one camp per term and group (decision 4).

### The website

No change needed. It groups a program's dates by Clubspot camp and heads each with the camp's name
(`programDates` in `src/lib/model.ts`), and camps Sync to Clubspot makes carry the assembled names. It can read
`terms` later, for example to show "2026 Spring" before a camp exists, but nothing asks for that yet.

### Sail Team

- **Plans:** reports group by term as now, with no "No term" group. The calendar labels as above. The Operations
  Plan's Terms list shows the year in each name.
- **Catalog → Offerings:** a Term column, and Group by Term beside Camp, Program and Session.
- **Sync from plan's review** shows term makes and changes first.

### Bonuses

Unchanged. A bonus by term is worked out on that term's net alone. The Performance Director's Fall bonus, in "2026
with winter programming", "2026 re-planned for Fall - with bonus" and the 2027 draft, names "2026 Fall" (renamed from
"Fall"). Its products include Boat charters, whose September is in the Operations Plan in "2026 Fall", so it counts,
as it does today. A bonus with no term still pays on the whole year. One limited to the year term "2026" counts only
the offerings in that term, such as Merchandise, not the whole year.

### A copy from another year

`copyParent` copies the terms, and `moveDates` moves their dates by whole years, as now. Two additions: each year in
a term's name moves too ("2026 Spring" → "2027 Spring", "2026-2027 Winter" → "2027-2028 Winter", "2026" → "2027"),
and `term_id` is cleared, so Sync from plan makes next year's catalog terms. A copy for the same year keeps it. It
still makes no catalog rows.

### Frozen 2026 plans

"2026 as originally planned" and "2026 re-planned for Fall" already have terms, and every offering but Merchandise is
in one. They need their terms renamed with the year, a "2026" term, and Merchandise put in it. Those are changes a
frozen plan refuses, so a Plan Admin turns each back into a draft, the migration changes it, and it's frozen again
([cyc-seattle/platform#415](https://github.com/cyc-seattle/platform/issues/415), decision 7). Totals come out the
same; only the names on their result rows change. Writing `term_id` back afterwards needs no unfreezing.

### Migration, in dependency order

1. **Schema:** add catalog `terms`, nullable `offerings.term_id`, and `plan_terms.term_id`.
2. **Plans:** in every Financial Plan, put the year in each term's name, add a year term where an offering has none,
   and put those offerings in it. Frozen plans are turned back into drafts for it and frozen again.
3. **Catalog backfill:** one catalog term per term of each year's plan in force, with its dates, and each catalog
   offering's term from the plan offering that links to it. Offerings no plan links, such as 2024 and 2025's, get
   their year's term ("2024", "2025") from a reviewed list.
4. **Readers and writers:** Sync from plan, the copy, the engine's naming, Sail Team's labels, reports and Catalog →
   Offerings, the Data Studio views and policies.
5. **Required:** make `plan_offerings.term_id` and `offerings.term_id` required. The published package's types change,
   so it's a breaking release.

## 4. Considered

- **(a) Keep `plan_terms` as they were, labels from the term.** The decided model is (a) plus catalog terms, the year
  in the name, and a required term.
- **(b) One shared list of seasons, no dates or year (Spring, Summer, Fall, Winter).** Replaced by terms with dates and
  the year in the name.
- **(c) Split sessions into a season window and options (model A).** Fixed only K Pod's repeated Fall dates, and
  redid #430.
- **(d) Camps, then seasons per program area:** planned camps, or seasons that are each one Clubspot camp. Sync from
  plan runs before the camp exists, adults don't go to camps, and a season that differs per program "doesn't match a
  calendar at all."

## 5. Still open

1. **Do labels drop the year?**
   - Yes, where the page already shows it: "J Pod · Spring"; a year term and a term all of a program's offerings share
     are left out: "Guppies Sailing · Week 3". _Recommended._
   - No, always the term's full name: "J Pod · 2026 Spring", "Guppies Sailing · 2026 Summer · Week 3".
2. **A camp with one program: its name from the program or its group?**
   - The program: "2026 Adult Learn to Sail", "2026 Open Boating", as the maintainer's example. _Recommended._
   - Always the group: "2026 Adult Sailing Classes".
3. **How do the singlehanded, high-performance and summer camps get names that read right?**
   - Change program groups: add Singlehanded Race Teams and High-performance Programs, and have a camp name skip a word
     its term already says ("2026 Summer Camps"). _Recommended._ Regatta Support and private lessons then sell in the
     Singlehanded camps only.
   - The same groups, but rename Summer Camps to Sailing Camps ("2026 Summer Sailing Camps"), which renames the
     website's home page card.
   - Accept the names as they come out ("2026 Spring Junior Race Teams").
4. **Which offerings share a Clubspot camp when Sync to Clubspot makes one?**
   - One camp per term and program group, so the name rule always has one term and one group. _Recommended_, to scope
     in #453.
   - Staff pick each session's camp, as Sync from plan asks today, and the name rule names only camps that fit.
5. **What's the Winter term called?**
   - "2026-2027 Winter": the plan's year first, both years for families. Copies move both. _Recommended._
   - "2026 Winter", the plan's year, so the camp is "2026 Winter Singlehanded Race Teams" for Dec 2026 – Feb 2027.
   - "2027 Winter", as Clubspot's camp is named, in the 2026 plan.
6. **Should the engine warn about a planned session outside its term's dates?**
   - Yes, a warning, as for an activity on a closed day; the year term never warns. _Recommended._
   - No; a term's dates only sort.
7. **How do the frozen 2026 plans change?**
   - A Plan Admin turns each back into a draft, the migration changes it, and each is frozen again, as decision 9 of
     #430 did for the repoints. Totals come out the same. _Recommended._
   - A reviewed one-off migration changes the frozen rows in place, as `cyc0022` did once. Faster, but it breaks the
     "frozen never changes" rule again.
8. **Adult Learn to Sail's term:** its 2026 runs are in "2026 Spring", "2026 Summer" and "2026 Fall" today.
   - Move them to the year term "2026", so its camp is "2026 Adult Learn to Sail" as the maintainer's example, and its
     P&L isn't split by term. _Recommended._
   - Keep them in the three terms; its camp then holds three terms, and the name rule can't name it.

## 6. Draft issue

Written with section 5's recommendations. For cyc-seattle/platform, with sail-team PRs alongside.

**Title:** Terms on every offering, in the plan and the catalog

```markdown
Part of [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430). Research:
`research/2026-11-30-seasons-sessions-options.md` in the workplace repo.

The planning calendar shows J Pod's 2026 offerings as "Mar 1" and "Sep 1": its Spring and Fall sessions are both
"Mondays & Wednesdays", and offerings lost the names that said "Spring" in
[cyc-seattle/platform#450](https://github.com/cyc-seattle/platform/pull/450). Terms fix it, and give camps and
offerings their full names.

## What a term is

A term is a named date range in a year's Operations Plan, such as "2026 Spring", Mar 1 – Jun 30. Its name includes
its year. A term for the whole year is called "2026". Every offering is in exactly one term, in the plan and in the
catalog. Terms are the same for every program.

## Plan

- Put the year in every term's name: "Spring" becomes "2026 Spring". Add a "2026" term to each 2026 Operations Plan
  and put Merchandise in it, and move Adult Learn to Sail's runs into it.
- `plan_offerings.term_id` becomes required.
- `plan_terms.term_id`: the catalog term it became, written back by Sync from plan to the term of that name in every
  Financial Plan for the year.
- Copying from another year moves the years in a term's name with its dates, and clears `term_id`.
- The engine warns about a planned session that starts outside its term's dates. The year term never warns.
- The two frozen 2026 plans are turned back into drafts, changed, and frozen again. Their totals stay the same.

## Catalog

- New `terms`: name (unique), first day, last day, `archived_at`.
- `offerings.term_id`, required once backfilled.
- Backfill: catalog terms from each year's plan in force, each offering's term from the plan offering that links to
  it, and "2024" and "2025" terms for older offerings.
- `sessions.clubspot_camp_id` stays: the camp a session is really sold in.

## Sync from plan

- Makes the plan's missing catalog terms first, and shows changed dates.
- Gives each offering it makes its term, and shows an offering whose term differs.

## Names

- An offering's full name: its term's name and its program's ("2026 Spring J Pod"), and the session where the program
  has several in that term ("2026 Fall K Pod · Tuesdays & Wednesdays").
- Labels leave out the year the page shows: "J Pod · Spring", "K Pod · Fall · Tuesdays & Wednesdays", "Guppies Sailing
  · Week 3".
- A Clubspot camp's full name: its term's name and its programs' group ("2026 Spring Doublehanded Race Team"), or its
  program's name when it has one ("2026 Adult Learn to Sail"). A word the term already says isn't repeated ("2026
  Summer Camps"). Sync to Clubspot
  ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)) uses it, with one camp per term and group.
- New program groups: Singlehanded Race Teams (Opti Race Team, ILCA Race Team, Regatta Support, Singlehanded Private
  Lessons) and High-performance Programs (Performance Clinics, ILCA Advanced).

## Sail Team

- Plan reports group by term with no "No term" group, and the calendar uses the labels above.
- Catalog → Offerings gets a Term column and Group by Term.
- Sync from plan's review shows term changes first.

## Not changing

Bonuses by term work as now. The Performance Director's Fall bonus names "2026 Fall", which holds Boat charters'
September.
```
