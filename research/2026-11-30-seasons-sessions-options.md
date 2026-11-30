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
- **Recommendation: model (b), one shared list of seasons,** with no dates and no year: Spring, Summer, Fall, Winter,
  in order. Each session, planned and catalog, is in one season. It replaces `plan_terms`. Labels become "J Pod ·
  Spring", "K Pod · Fall · Tue & Wed", "Guppies · Week 3".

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

| Programs                                    | Season (plan term)                                                                | Session                                                                                                     | Options                                                                                                                                                         |
| ------------------------------------------- | --------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summer camps (Guppies, Youth, Teen)         | Summer                                                                            | Week 1 … Week 10, Jun 22 – Aug 28, on "2026 Summer Sailing Camps"                                           | None                                                                                                                                                            |
| J Pod                                       | Spring, Fall                                                                      | Spring Doublehanded (Mar 9 – May 21), Fall Doublehanded (Sep 8 – Nov 1), one camp each                      | One each, both called "Mondays & Wednesdays"                                                                                                                    |
| K Pod                                       | Spring, Fall                                                                      | The same two                                                                                                | Spring: one, "Tuesdays, Wednesdays or Thursdays". Fall: three, "Tue & Thu", "Tue & Wed", "Wed & Thu", same dates. The plan has one Fall row, "Tue & Thu"        |
| L Pod                                       | Spring, Fall                                                                      | The same two                                                                                                | "Tuesdays & Thursdays" each season; in Fall it shares that Clubspot session with K Pod                                                                          |
| Singlehanded race teams (Opti, ILCA)        | Spring, Summer, Fall, Winter                                                      | One camp per season. Fall: Sep 7 – Nov 22                                                                   | Fall: "Full program" (7 classes), and for the regional teams "Weekends only" (Sep 19 – Nov 22) and "Weekdays, by the session" (Sep 7 – Nov 1). Winter: drop-ins |
| Adult Learn to Sail                         | Spring, Summer, Fall: one camp, "2026 Adult Learn to Sail", covers all three      | Seven runs, such as "Weekdays, May 12th – 28th"                                                             | None. The plan planned it by month ("Weekends, May", "Weekdays, July")                                                                                          |
| Regattas (Regatta Support, 420 Race Team)   | Summer, Fall                                                                      | Each regatta is a session in a team's camp, such as Pumpkin Bowl or JAM Regatta; a "3-Pack" spans Aug – Sep | The 3-Pack is a bundle option across three regattas. The plan planned Regatta Support by month                                                                  |
| Open Boating                                | Spring, Summer, Fall in the first 2026 plan (by month); not in the re-planned one | One, "Summer", May 12 – Oct 4, its own camp                                                                 | None                                                                                                                                                            |
| Clinics (Opti and ILCA Performance Clinics) | Summer, and "Labor Day" in Fall                                                   | Clinic weekends and days on "2026 Summer High-performance programs", which runs into September              | "Full program", "Full week", single days of a five-day clinic                                                                                                   |
| ILCA Advanced                               | Summer                                                                            | Same camp                                                                                                   | "Full program", "June", "July", "August"                                                                                                                        |

What this shows:

- **A season holds sessions from several camps.** Fall 2026 has Fall Doublehanded, Fall Singlehanded, Adult Learn to
  Sail's September runs, the Labor Day clinics on the Summer High-performance camp, and Octoberfest on the Summer 420
  camp. So a camp can't stand in for the season.
- **A camp can hold several seasons.** Adult Learn to Sail is one camp for Spring, Summer and Fall. The Winter
  Singlehanded camp starts with a Thanksgiving clinic in November.
- **A session is in one season.** No 2026 session needs two. The nearest is the 420 "3-Pack" (Aug 14 – Sep 13), which
  staff would put in Summer.
- **A season's dates aren't a fact.** Fall is Sep 8 – Nov 1 for the doublehanded teams and Sep 7 – Nov 22 for the
  singlehanded ones. The plans' terms guess: in every live 2026 plan, Spring is Mar 1 – Jun 30 and Summer is May 1 –
  Sep 30, so they overlap by two months. Two archived 2026 drafts end Fall on Nov 22 instead of Nov 30, and start
  Summer on Jun 6. The engine reads term dates only to sort terms (`compareTerms` in `src/planning/terms.ts`). No
  number depends on them.

## 2. Three models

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
  from the Financial Plan, or from the session's dates in the catalog. That's decision 2. The rest of this section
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
- **Sail Team:** the planning calendar and reports name an offering "J Pod · Spring", "K Pod · Fall · Tue & Wed",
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

### Side by side

|                                          | (a) Terms, as is          | (b) Shared seasons                                   | (c) Session + option                           |
| ---------------------------------------- | ------------------------- | ---------------------------------------------------- | ---------------------------------------------- |
| "J Pod · Spring" on the calendar         | Yes, from the term        | Yes, from the session's season                       | Yes, from the session's name                   |
| Same seasons in every Financial Plan     | No, each plan has its own | Yes                                                  | No, each plan's sessions                       |
| Season in the catalog and on the website | No                        | Yes                                                  | Per camp only                                  |
| Adult Learn to Sail split by season      | Plan only                 | Yes                                                  | Yes, three sessions in one camp                |
| K Pod Fall dates in one place            | No, three sessions        | No, three sessions                                   | Yes                                            |
| Clubspot link                            | One per session           | One per session                                      | Split between options and option-less sessions |
| Copy from another year                   | Moves terms               | Nothing to move (lasting seasons)                    | Moves both levels                              |
| Size of the change                       | One Sail Team PR          | A schema PR, a data move, engine, Sail Team, website | Most of #430 again                             |

## 3. Recommendation

**(b), with lasting seasons on the session.** It puts the season where staff think it is, in one list every plan and
the catalog share, and removes `plan_terms`, whose dates nothing uses and whose copies already disagree. It keeps
model B's sessions, which match Clubspot one to one and have just shipped. (c) fixes only K Pod's three repeated
dates, at the cost of redoing #430, and still leaves the season across camps without a home.

Until (b) lands, the calendar keeps showing "Mar 1": #430's comment says no stopgap label fix, and (a)'s label change
would be thrown away by (b)'s.

## 4. Decisions for the maintainer

1. **Where does the season live?**
   - (b) One shared `seasons` list that planned and catalog sessions point at, replacing `plan_terms`. _Recommended._
   - (a) Keep `plan_terms` per Financial Plan; Sail Team's labels read the term. The catalog has no season.
   - (c) Split catalog sessions into season windows and options, as model A.
2. **Is a season a lasting name, or one per year with dates?**
   - Lasting: Spring, Summer, Fall, Winter, in order, with no year and no dates; the year is the plan's or the
     session's. A copy from another year needs nothing new. _Recommended._
   - Per year: Fall 2026 with first and last day. Someone makes each year's seasons, and a copy from another year
     needs them first, so only a Catalog Writer could start one.
3. **What's it called?**
   - "Season", the word staff use. _Recommended._ It retires "term" from planning, which the 2026-11-14 vocabulary
     decision chose for the Operations Plan's periods.
   - "Term", as the Operations Plan says today.
4. **What has the season: the session, or each offering?**
   - The session; an offering's season is its session's. One edit per session, and K Pod's three Fall options can't
     disagree. _Recommended._
   - Each offering, as `term_id` is today. Allows two programs in one session to be in different seasons, which no 2026
     session needs.
5. **Must every session have a season?**
   - Required for planned sessions in a Program Plan; optional in the catalog, so a Clubspot session no plan made
     waits for staff, and clubspot-sync reports it. _Recommended._
   - Required everywhere: whoever makes a catalog session must pick its season, including for a private lesson added
     mid-season.
   - Optional everywhere: a planned offering in no season is left out of the season P&L and season bonuses, as an
     offering in no term is today.
6. **How do frozen 2026 plans move from terms to seasons?**
   - A Plan Admin turns each back into a draft, the migration fills seasons and drops terms, and each is frozen again,
     as decision 9 of #430 did for the repoints. Their results are worked out again and should come out the same.
     _Recommended._
   - A reviewed one-off migration changes the frozen rows in place, as `cyc0022` did once. Faster, but it breaks the
     "frozen never changes" rule again.
7. **How does the calendar name an offering?**
   - The program, then the season when it's the program's only session that season, else the season and the session:
     "J Pod · Spring", "K Pod · Fall · Tue & Wed", and for camp weeks the session alone, "Guppies · Week 3". _Recommended._
   - Always the program, season and session: "J Pod · Spring · Mondays & Wednesdays". Longer, never ambiguous.
