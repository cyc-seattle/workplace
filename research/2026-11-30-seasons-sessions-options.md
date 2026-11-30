---
tags: [research, planning, catalog, sessions, seasons]
---

# Seasons, sessions and options

For [cyc-seattle/platform#430](https://github.com/cyc-seattle/platform/issues/430), after the maintainer found on
2026-11-30 that the planning calendar shows J Pod's 2026 offerings as "Mar 1" and "Sep 1" instead of "Spring" and
"Fall". The maintainer: "we somehow lost a concept when we removed the names from offerings. It's a grouping of
offerings by 'season': Spring, Summer, Fall... which is how we think about things, more so than by session." And on
`plan_terms`: "Now I'm second-guessing the need for plan_terms at all."

Read on 2026-11-30: platform `main` at `84cc17ca`
([cyc-seattle/platform#454](https://github.com/cyc-seattle/platform/pull/454)), its `docs/planning-schema.md`,
`schemas/core.yaml`, `schemas/planning.yaml` and `src/planning/terms.ts`; sail-team `main` at `40e66072`
(`src/model/reports.ts`); [2026-11-29-catalog-sessions.md](2026-11-29-catalog-sessions.md) and
[2026-11-30-plan-vs-catalog.md](2026-11-30-plan-vs-catalog.md); and prod's terms, planned sessions, catalog sessions
and Clubspot camps, read through Directus. Nothing was written to prod.

## The answer in short

- **Three levels.** A **season** is how staff think about the year: Spring, Summer, Fall, Winter. A **session** is a
  dated slot a camp sells, such as Week 8 or Fall Doublehanded's season. An **option** is what a family picks inside
  it, such as K Pod's "Tuesdays & Wednesdays" or "Weekends only".
- **Model B made session and option one level**, one to one with Clubspot's sessions, and that's working. Nothing
  here argues for splitting them again.
- **The season is the level that's homeless.** In the plan it's `plan_terms`, one copy per Financial Plan, with dates
  that overlap and differ between plans. In the catalog it's nowhere: the camp's name ("2026 Fall Doublehanded Race
  Team") hints at it, but the Adult Learn to Sail camp runs Spring, Summer and Fall. Offerings' own names used to carry
  it ("J Pod Spring"), and [cyc-seattle/platform#450](https://github.com/cyc-seattle/platform/pull/450) dropped them.
- **The maintainer's answer, 2026-11-30:** "You say that 'term' isn't a camp - but that's exactly how we used it
  before with Clubspot. Adult LTS isn't split into seasons in Clubspot, because and only because, that's how we setup
  the Clubspot camp for it... It's 'term' or 'season' was just an artifact of that. So maybe I never needed term or
  season at all?" That's model (d), added below.
- **Within each program area, 2026's terms are its camps,** apart from Learn to Sail, a few sessions on the edge of a
  camp, and Singlehanded's Summer, which is two camps ([section 2](#2-what-terms-feed-and-how-they-line-up-with-camps)).
  Nothing adds up a term across program areas. Terms feed one thing a camp can't: the Performance Director's Fall
  bonus counts Boat charters, which isn't in any camp.
- **Recommendation: model (d), the camp is the grouping.** No terms and no seasons. A plan gets planned camps, which
  Sync from plan links to Clubspot camps, and a bonus names its own first and last day. Labels become "J Pod · Spring"
  (from the planned camp's short label), "K Pod · Fall · Tuesdays & Wednesdays", "Guppies · Week 3". Model (b), one
  shared list of seasons, was the recommendation before the maintainer's answer, and stays the choice if staff want
  Spring, Summer and Fall across program areas.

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

## 3. Four models

### (a) Keep model B and `plan_terms`; the label reads the term

Nothing in the schema changes. The season stays a plan term.

- **Plan:** as today. Each Operations Plan lists its terms with dates, and each plan offering picks one.
- **Catalog:** no season. A catalog session knows its season only through a plan session that links to it, and a
  Clubspot session no plan made has none.
- **Sync from plan:** as today. It carries no season to the catalog, since there's nowhere to put it.
- **clubspot-sync:** no change.
- **Website:** groups by camp, as [cyc-seattle/csc-website#45](https://github.com/cyc-seattle/csc-website/pull/45)
  does. It can't say "Spring" except through the camp's name, and Adult Learn to Sail stays one block for three
  seasons.
- **Sail Team:** the planning calendar and reports name an offering by its term when its session's name repeats:
  "J Pod · Spring". Catalog → Offerings can't group by season.
- **A copy from another year:** copies the terms, moved by whole years, as now.
- **What migrates:** nothing. One Sail Team change to `numberedOfferings`.
- **Left over:** every Financial Plan keeps its own seasons, which can drift; terms overlap; the catalog, the website
  and Clubspot-only sessions have no season.

### (b) One shared list of seasons, replacing `plan_terms`

A new catalog list, `seasons`, that planned and catalog sessions point at.

- **The list:** as the brief framed it, a season per year with dates (Fall 2026, Sep 1 – Nov 30). I'd rather make it
  lasting, like a program area: Spring, Summer, Fall, Winter, each with a `sort`, no year and no dates. The year comes
  from the Financial Plan, or from the session's dates in the catalog. It's one of the (b) decisions in section 5. The rest of this section
  works for either.
- **Plan:** `plan_sessions.season_id` (required in a Program Plan, like `term_id` today). A plan offering's season is
  its planned session's, so `plan_offerings.term_id` goes. `plan_bonus_owners.term_id` becomes `season_id` ("pay this
  bonus on Winter's net"). `plan_terms` goes, and the Operations Plan no longer lists seasons. The engine adds up P&L
  and bonuses by season, in `sort` order, as it does by term.
- **Catalog:** `sessions.season_id`. A camp week, a team's season, an option and a regatta each name their season, so
  K Pod's three Fall options and J Pod's Fall are all Fall, and Adult Learn to Sail's runs are Spring, Summer or Fall.
- **Sync from plan:** a planned session's season goes onto the catalog session it makes, and the difference shows a
  changed season like a changed name or date.
- **clubspot-sync:** Clubspot has no seasons. A catalog session with no planned session behind it, such as a private
  lesson or a drop-in added mid-season, has no season until staff set one. clubspot-sync can report "session has no
  season" as a finding, like its naming findings.
- **Website:** can group a program's dates by season ("Spring · Mondays & Wednesdays · Mar 9 – May 21"), and split
  Adult Learn to Sail's camp by season.
- **Sail Team:** the planning calendar and reports name an offering "J Pod · Spring", "K Pod · Fall · Tuesdays & Wednesdays",
  "Guppies · Week 3": the program, then the season if it's the only session that season, else the session too.
  Catalog → Offerings gains a Season group. The Operations Plan's Terms tab goes.
- **A copy from another year:** with lasting seasons, each planned session keeps its season; nothing to move or make.
  With per-year seasons, the copy has to find or make next year's, a catalog write that
  [cyc-seattle/platform#445](https://github.com/cyc-seattle/platform/pull/445) took out so any Plan Admin can copy.
- **What migrates:**
  1. Add `seasons` (Spring, Summer, Fall, Winter), `sessions.season_id`, `plan_sessions.season_id`,
     `plan_bonus_owners.season_id`.
  2. Fill planned sessions' seasons from their offerings' terms, by the term's name. The migration stops on a planned
     session whose offerings are in different terms, and on a term named something else ("Labor Day" is a planned
     session, not a term, so that's fine).
  3. Fill catalog sessions' seasons from the planned sessions linked to them, and the rest from a reviewed list
     (by camp and first day).
  4. Switch the engine, results (`term_id`, `term_name`, `term_starts_on` on result rows become season ones), Sail
     Team, and the website.
  5. Drop `plan_terms`, `plan_offerings.term_id` and `plan_bonus_owners.term_id`. The published package's types change,
     so it's a breaking release.
  - **Frozen plans** ("2026 as originally planned", "2026 re-planned for Fall") hold terms and term links. Steps 2 and
    5 change their rows, which only a Plan Admin turning each back into a draft and freezing it again allows
    ([cyc-seattle/platform#415](https://github.com/cyc-seattle/platform/issues/415)). The terms map one to one by name,
    so their results come out the same, but they're worked out again on refreeze.

### (c) Model A revisited: the session is the season window, the option its own level

A catalog session becomes one camp's season ("Fall", Sep 7 – Nov 22, on Fall Singlehanded), and a new `options` level
holds what a family picks, each with its own Clubspot session link and optional dates of its own.

- **Plan:** `plan_sessions` become season windows; plan offerings pick a program, a session and an option. A camp week
  is an option of a "Summer" session, and each regatta an option of its team's season. `plan_terms` could go, with the
  session's name as the season, but two camps' "Fall"s are only alike by name.
- **Catalog:** `sessions` (name, dates, camp) and `options` (session, name, optional dates, Clubspot session). An
  offering is a program in an option, or in a session where there are none.
- **Sync from plan:** makes sessions and options in two steps, and compares both.
- **clubspot-sync:** the Clubspot link moves from the session to the option, since Clubspot's session is the option.
  A camp with no options needs one option per session anyway, or two kinds of link.
- **Website:** "Fall · Sep 7 – Nov 22" with choices under it; Weekends only still shows its own dates, from the option.
- **Sail Team:** a K Pod Fall date change is one edit, not three. Every screen that reads sessions now reads two
  levels.
- **A copy from another year:** copies both levels and moves both levels' dates.
- **What migrates:** almost all of #430 again. The 216 catalog sessions become options under new parent sessions,
  their Clubspot links move, the readers switched in
  [cyc-seattle/platform#434](https://github.com/cyc-seattle/platform/pull/434) and #450 switch again, and the planned
  sessions made in [cyc-seattle/platform#443](https://github.com/cyc-seattle/platform/pull/443) are regrouped.
- **Left over:** the season across camps is still just a matching word, so the planning P&L by season, the website,
  and Adult Learn to Sail's one camp for three seasons still need (b)'s list or the terms.

### (d) The camp is the grouping; no term or season

The maintainer's idea, 2026-11-30: a term was always a Clubspot camp, and Adult Learn to Sail isn't split by season
only because its camp wasn't. So drop terms and seasons and group by camp. [Section 2](#2-what-terms-feed-and-how-they-line-up-with-camps)
mostly bears it out: within a program area, a 2026 term is one camp, or two for Singlehanded's Summer.

- **Catalog:** no change. A catalog session is in a Clubspot camp (`sessions.clubspot_camp_id`).
- **Plan:** a new plan row, `plan_camps`, in each Program Plan: `name` with no year ("Spring Doublehanded Race
  Team"), a short `label` ("Spring"), `sort`, `clubspot_camp_id` (the camp it became, or none), and `copied_from_id`.
  It's a plan row because next year's camp doesn't exist in Clubspot when the plan is drafted. `plan_sessions` gains
  `plan_camp_id`, required in a Program Plan. `plan_terms` and `plan_offerings.term_id` go. The Operations Plan's
  charters, merchandise and storage have no camp.
- **Engine:** the program area report groups by planned camp, in `sort` order, where it grouped by term. The
  engine's `program_area_term` rows become one row per area and planned camp, or go, since nothing reads them.
- **Bonuses:** the one thing a camp can't carry. The Performance Director's Fall bonus counts the Fall Singlehanded
  camp's offerings and Boat charters' September, which is in no camp. So a bonus names its own first and last day
  (Fall: Sep 1 – Nov 30), and counts each offering whose planned session starts in it. That gives the same bases as
  today's terms, and a bonus's period is a term of the job, so it belongs on the bonus. Decision 5.
- **Sync from plan:** a session it makes goes in its planned camp's Clubspot camp, so the person applying no longer
  picks one. A planned camp with no Clubspot camp yet shows a link to make: the person picks the Clubspot camp, and the
  link is written back to the planned camp in every Financial Plan for the year, as for sessions (`samePlannedRows`).
  Sync to Clubspot ([cyc-seattle/platform#453](https://github.com/cyc-seattle/platform/issues/453)) could later make
  the camp itself.
- **clubspot-sync:** no change.
- **Website:** no change. It already groups dates by camp
  ([cyc-seattle/csc-website#45](https://github.com/cyc-seattle/csc-website/pull/45)).
- **Sail Team:** the calendar takes "Spring" from the planned camp's label (below). Catalog → Offerings already
  groups by camp. The Operations Plan's terms go.
- **A copy from another year:** planned camps copy like planned sessions, with `clubspot_camp_id` cleared and their
  name and label kept, since neither has a year. Nothing moves, and it makes no catalog rows.
- **What migrates:**
  1. Add `plan_camps` and `plan_sessions.plan_camp_id`, and the bonus's first and last day.
  2. Make each Program Plan's planned camps from a reviewed list: one per Clubspot camp its planned sessions are in,
     through their catalog session, and a place for each planned session with no catalog session, such as Adult Learn
     to Sail's "Weekends, May" (Adult Learn to Sail), Regatta Support's "October" (Fall Singlehanded) and the Opti
     clinics' "Labor Day" (Summer High-performance).
  3. Give each bonus limited to a term that term's dates.
  4. Switch the engine, results, Sail Team's reports and calendar, and the Data Studio views and policies.
  5. Drop `plan_terms`, `plan_offerings.term_id` and `plan_bonus_owners.term_id`. A breaking release of the package.
  - Frozen plans: as for (b), each is turned back into a draft, moved, and frozen again. Their totals come out the
    same; only their report groups change.

**Adult Learn to Sail** under (d):

- **One camp, as now.** Its sessions' names already say when they run ("Weekdays, May 12th – 28th"), so the calendar
  and reports read "Adult Learn to Sail · Weekdays, May 12th – 28th" and need no season. The Learn to Sail report shows
  one group, Adult Learn to Sail, then Open Boating. Learn to Sail has no bonus, so nothing is paid by season there.
- **Or three camps in Clubspot,** "2027 Spring Adult Learn to Sail" and so on. The report would split by season, at the
  cost of three registration pages and three camps to set up each year. Nothing financial needs it. Decision 6.

**The calendar label** under (d). It needs "Spring" from somewhere:

- **A short label on the planned camp** ("Spring", "Fall", "High-performance"), typed once and copied every year.
  _Recommended._
- **Worked out from the camp's name,** by dropping the year and the words it shares with the program's group:
  "2026 Spring Doublehanded Race Team" less "Doublehanded Race Team" is "Spring". It's guesswork, like the name parsing
  #450 removed, and "2026 Summer High-performance programs" has no group to drop.
- **The camp's full name:** "J Pod · Spring Doublehanded Race Team". Never wrong, but long in a calendar lane.

The rule, with the label: the program, then the session's name when the program is in one camp ("Guppies · Week 3",
"Adult Learn to Sail · Weekdays, May 12th – 28th"); else the camp's label when it has one session in that camp
("J Pod · Spring"); else both ("K Pod · Fall · Tuesdays & Wednesdays").

### Side by side

|                                            | (a) Terms, as is          | (b) Shared seasons                                   | (c) Session + option            | (d) Camps                                                     |
| ------------------------------------------ | ------------------------- | ---------------------------------------------------- | ------------------------------- | ------------------------------------------------------------- |
| "J Pod · Spring" on the calendar           | Yes, from the term        | Yes, from the session's season                       | Yes, from the session's name    | Yes, from the planned camp's label                            |
| Same grouping in every Financial Plan      | No, each plan has its own | Yes                                                  | No, each plan's sessions        | Yes once linked: each planned camp links to one Clubspot camp |
| Grouping in the catalog and on the website | No                        | Yes                                                  | Per camp only                   | Yes, the camp, as now                                         |
| Adult Learn to Sail by season              | Plan only                 | Yes                                                  | Yes, three sessions in one camp | Only if its camp is split in Clubspot                         |
| Spring, Summer, Fall across areas          | Yes, by term name         | Yes                                                  | By name only                    | No                                                            |
| Bonus by period                            | By term                   | By season                                            | By term                         | By the bonus's own dates                                      |
| Concepts                                   | Term, session             | Season, session                                      | Session, option                 | Camp, session                                                 |
| Copy from another year                     | Moves terms               | Nothing to move (lasting seasons)                    | Moves both levels               | Nothing to move                                               |
| Size of the change                         | One Sail Team PR          | A schema PR, a data move, engine, Sail Team, website | Most of #430 again              | A schema PR, a data move, engine, Sail Team                   |

## 4. Recommendation

**(d): group by camp, with no term or season.** It uses a grouping Clubspot, the catalog and the website already have,
and removes a concept rather than adding one. Within each program area, 2026's terms were already its camps, apart
from Learn to Sail, where the camp was set up for the whole year and the session names say when. The two things terms
did that a camp can't are small: a bonus gets its own first and last day, and the calendar gets a short label for each
planned camp. Sessions on a camp's edge, such as the Labor Day clinics, sit in the camp they're sold in, which is
where their registrations already are.

Choose **(b)** instead if staff want to read Spring, Summer or Fall across program areas, which nothing does today.
(a) keeps two groupings that mostly say the same thing, and (c) redoes #430.

Until this lands, the calendar keeps showing "Mar 1": #430's comment says no stopgap label fix.

## 5. Decisions for the maintainer

1. **What groups offerings within a year?**
   - (d) The camp: planned camps in the plan, Clubspot camps in the catalog; no terms or seasons. _Recommended._
   - (b) One shared list of seasons that planned and catalog sessions point at, replacing `plan_terms`.
   - (a) Keep `plan_terms`; Sail Team's labels read the term.
   - (c) Split catalog sessions into season windows and options, as model A.
2. **Where do planned camps live?**
   - In each Program Plan, beside its planned sessions. No 2026 camp has programs from two program areas.
     _Recommended._
   - In the Operations Plan, shared by every Program Plan, as terms are today.
3. **Must a planned session in a Program Plan have a planned camp?**
   - Yes, as the plan's sessions are what's sold in camps. _Recommended._
   - No; one in no camp is reported in its own group, as an offering in no term is today.
4. **Where does the calendar's "Spring" come from?**
   - A short label on each planned camp ("Spring"), typed once and copied each year. _Recommended._
   - Worked out from the camp's name.
   - The camp's full name ("J Pod · Spring Doublehanded Race Team").
5. **How does a bonus limited to part of the year say which part?**
   - Its own first and last day; it counts each offering whose planned session starts in them. Gives the same bases as
     today's terms, Boat charters included. _Recommended._
   - A list of planned camps. Boat charters, in no camp, would drop out of the Fall bonus.
   - No limit: a bonus is on the year. The Fall and Winter bonuses become one, and a loss in one lowers the other.
6. **Adult Learn to Sail: one camp, or one per season?**
   - One camp, as now; its session names say when. _Recommended._
   - A Spring, a Summer and a Fall camp in Clubspot each year.
7. **How does the calendar name an offering?**
   - The program, then the session when the program is in one camp ("Guppies · Week 3"), else the camp's label when
     it has one session there ("J Pod · Spring"), else both ("K Pod · Fall · Tuesdays & Wednesdays"). _Recommended._
   - Always the program, the camp's label and the session: "J Pod · Spring · Mondays & Wednesdays". Longer, never
     ambiguous.
8. **How do the frozen 2026 plans move off terms?**
   - A Plan Admin turns each back into a draft, the migration moves it, and each is frozen again, as decision 9 of
     #430 did for the repoints. Totals come out the same. _Recommended._
   - A reviewed one-off migration changes the frozen rows in place, as `cyc0022` did once. Faster, but it breaks the
     "frozen never changes" rule again.

If the answer to 1 is (b) instead, three more decisions follow:

- **Is a season a lasting name or one per year?** Lasting (Spring, Summer, Fall, Winter, in order, no dates), so a
  copy from another year needs nothing new, _recommended_; or per year with dates, which a Catalog Writer makes first.
- **What's it called?** "Season", the word staff use, _recommended_; or "term", as the Operations Plan says today.
- **What has the season?** The session, so K Pod's three Fall options can't disagree, _recommended_; or each
  offering, as `term_id` is today.
