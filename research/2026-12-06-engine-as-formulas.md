# The planning engine as stored formulas?

Research for the maintainer's question of 2026-12-06: should the planning engine be rewritten as spreadsheet-like
formulas, stored with each Financial Plan, so a plan records exactly how its numbers were worked out, and only what
depends on an edit is worked out again? It draws on `platform` at `a9b7691c` (after
[cyc-seattle/platform#473](https://github.com/cyc-seattle/platform/pull/473)), sail-team's `main`,
[2026-11-29-directus-load.md](2026-11-29-directus-load.md), [2026-12-06-directus-load-followup.md](2026-12-06-directus-load-followup.md),
[cyc-seattle/platform#426](https://github.com/cyc-seattle/platform/issues/426), and the tools' own docs.

## Recommendation

**Don't rewrite the engine as formulas.** The idea fits two of the four goals well, but each of those has a smaller
fix, and a rewrite would be the biggest job the planning work has had:

- **Speed** comes almost entirely from break-even, not from recalculating the whole plan. Make break-even cheap, or
  drop it, and a draft's engine time falls from seconds to a fraction of a second, with no new parts.
- **Knowing how a plan was worked out** needs two things the engine doesn't keep today: the exact inputs (a frozen
  plan doesn't keep the catalog it was worked out from) and a runnable copy of the exact engine. Stored formulas
  would hold neither the catalog nor the rules that wrote them. Storing each engine by its hash, and each frozen plan's
  inputs, gives both.
- **Readable figures** are already half built: every line carries an `explanation`, such as "40000¢ × 12 enrolled",
  which sail-team shows under the line. Make those explanations fuller and give them to every figure, in a staffer's
  words. That's "formulas" as something the engine writes down, not something it runs.

So the plan is option B below, with break-even made cheap (or dropped, if the maintainer prefers), in about 8–11
PRs. Stored formulas (option A) would be 15–25 PRs, would still need TypeScript for the warnings and staffing checks,
and would get its speed only by keeping each draft's sheet alive in memory: the cache the maintainer has already
turned down.

**Decisions for the maintainer** (with a recommendation for each):

1. Break-even: keep it and make it fast, with the same answers (recommended), redefine it as a simple formula, or drop
   it. See [Dropping break-even](#dropping-break-even).
2. Where stored engines live: a Directus collection (recommended: one backup, one access model) or a Cloud Storage
   bucket.
3. Whether a frozen plan keeps its inputs as one compressed JSON file (recommended) or as copied catalog rows.

## What we're solving

### Why runs are slow

A draft run in prod takes 3–13 s, 4.8 s on average (160 runs, 2026-11-30 to 12-06). It clears the draft's results,
reads the catalog and the plan, runs the engine on a worker thread, and writes the results back.

The engine's time is mostly break-even (`breakeven`, `src/planning/engine.ts:109`). For each offering with a
capacity, it works out the offering's slice of the plan again at 1 sailor, 2 sailors, and so on up to the capacity,
until the offering pays its way. Each try runs the whole calculation on the slice, staffing and fleet checks
included, though the checks' warnings are thrown away. So a plan with 180 offerings of capacity 20 can run the
calculation thousands of times.

- Another worker profiled a real-sized plan (180 offerings) locally: about 3 s in the engine, 96% of it break-even.
- I checked it on a made-up plan of 180 offerings, 900 activities and 150 shared blocks: 80–90 ms with break-even,
  15–20 ms without. Break-even was 80% of the time even though every offering in it paid its way at 1 sailor, so
  each search stopped at once. With real prices it searches further.
- How long the reads and writes take in prod isn't known yet. [cyc-seattle/platform#470](https://github.com/cyc-seattle/platform/pull/470)
  logs each part, but no draft has run since Directus last restarted.

So the plan doesn't recalculate too much. It recalculates one offering's slice up to 20 times over, for one
column.

### What "how it was worked out" needs

Today each result records `platform_version`, such as `3.0.0+engine.4bf7ee983f42`: the release and a hash of the
engine's code (`stacks/backend/engine-files.ts`). A frozen plan's results are worked out once and never change.
That says which engine did it, but three gaps keep you from rerunning or explaining it later:

1. **The inputs aren't all kept.** A frozen plan's own rows are frozen, but the catalog isn't. Recalculating an old
   plan uses today's products, accounts, boat classes and fleet (docs/planning-schema.md). So even the same engine
   can give different numbers.
2. **Only today's engine can run.** Directus has only the engine it was deployed with. The old one is in git, under
   its release tag, but nothing can run it against a plan without a developer.
3. **The working isn't written down,** apart from each line's short `explanation`. A P&L figure, an indirect cost
   share or a bonus can't say what went into it.

Gap 1 matters most, and stored formulas wouldn't close it: they'd hold the plan's numbers and how they combine, but
the catalog values in them would have to be copied in anyway, which is gap 1's fix on its own.

## The options

### A. The engine as stored formulas

Each Financial Plan gets a sheet: one cell for each input (each offering's price, enrollment, each block's staff),
and one formula cell for each figure ("revenue = price × enrollment"), with the formulas stored with the plan. An edit
changes an input cell, and the formula engine recalculates only the cells that depend on it.

Formula engines that could run it:

| Engine                                                 | What it is                                                                                                   | License                                                                        | Fit                                                                                                     |
| ------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------- |
| [HyperFormula](https://hyperformula.handsontable.com/) | TypeScript, headless, a real dependency graph that recalculates only what changed, about 400 Excel functions | GPLv3, or a commercial license priced by quote, as a subscription or perpetual | The most capable. See the license note below.                                                           |
| [IronCalc](https://github.com/ironcalc/IronCalc)       | Rust, with WebAssembly and Node bindings, reads and writes .xlsx                                             | MIT or Apache 2.0                                                              | Free to use, but pre-1.0 (0.x), and built to run workbooks, not to be driven by code.                   |
| [formula.js](https://github.com/formulajs/formulajs)   | Excel's functions in JavaScript                                                                              | MIT                                                                            | Only the functions: no cells, no dependency graph, no partial recalculation. We'd build those.          |
| Our own small language                                 | A parser and evaluator we write                                                                              | Ours                                                                           | Full control, but we'd own the parser, the graph and partial recalculation. Too much for one volunteer. |

**HyperFormula's license.** Under GPLv3 you set `licenseKey: "gpl-v3"`. Its docs offer GPLv3 for non-commercial and
open-source projects. Platform and sail-team are both Apache 2.0, and Apache 2.0 code may be combined into a GPLv3
work, so CYC may use it. What follows:

- Run only inside Directus, it's never handed to anyone, so GPLv3 asks nothing more. (GPLv3 isn't the AGPL; serving
  results over the web isn't "conveying".)
- `@cyc-seattle/platform/planning` is published for apps to load. If it depends on HyperFormula, anyone who ships
  it, such as sail-team's bundle sent to every browser, ships a GPLv3 work. Its source must be offered under GPLv3.
  Ours is public already, so that's a constraint on the license we offer, not a cost. But it ties every app that
  loads the engine to GPLv3.
- A commercial license is quoted by Handsontable's sales team, priced by end users. A subscription would be a
  recurring fee, which goal 3 rules out; a perpetual one might not. One pricing tracker says the GPLv3 option has
  been withdrawn for new users. The official docs still offer it, so that's unconfirmed, but it's a risk.

**Goals:**

1. _Know how it was worked out_: partly. The formulas show how the numbers combine. But the formulas are written by
   code that turns plan rows into cells, and that code is the rules. Change a rule and you have a new generator, so
   a draft still needs the generator's version, and a rerun still needs the old generator. The catalog values must
   be copied in too. So this needs everything option B needs, plus the formulas.
2. _Fast_: only with a sheet that stays in memory. Building a sheet of tens of thousands of cells from scratch on
   each run costs about what running the engine does, so the speed comes from keeping each draft's sheet alive in
   Directus between edits and changing only the cells an edit touches. That's a cache of each draft, which the
   maintainer rejected as too complicated. It's lost on each restart, and the hook must keep it in step with the
   database. Adding a row, such as a new activity, changes the sheet's shape, not just a value.
3. _Simple to run_: no. A new runtime inside Directus, a generator, and the TypeScript that stays (below). Two
   engines run side by side until they agree on every plan.
4. _Readable_: the formulas would be in cell terms ("=B12*C12"), not a staffer's, unless we name every cell. Showing
   them well in sail-team means writing the same explanations option B writes.

**What formulas can't express well:**

- **Staffing and fleet checks.** Most of the engine (`staffing.ts`, 1,046 lines) sweeps through time: which blocks are
  on the water at each moment, how many coach boats they need, which spare class can stand in, the fewest more boats
  of the class that seats the most. That's looping and choosing, not arithmetic. It would stay in TypeScript, so the
  engine would be half formulas and half code.
- **Warnings.** Each is a sentence naming offerings, dates and times ("Mon-Fri July 5-9, 9:00 am-4:00 pm: 7 coach
  boats needed. CSC has 6."). Formulas can produce text, but not like that.
- **Pools and shared costs.** Splitting each pooled line over offerings by MTDC, and keeping each line's total to the
  cent by rounding running totals in a set order, is possible but awkward: the cells depend on how many offerings
  and lines there are.
- **Staffing shares.** A block's costs split among its offerings by enrollment, and among each offering's activities.
  Fine as formulas, but the cell layout changes whenever a block or activity is added.
- **Bonuses.** Per term, only above zero, split by revenue, or evenly with a warning. Fine as formulas.
- **Break-even.** A search, so either a goal-seek or a column of the whole slice for every sailor count, 1 to
  capacity, for every offering: the same work as today, held in cells.

**Sail-team:** a "how this was worked out" view would follow each figure to its formula and inputs. Without names for
every cell, that shows spreadsheet references, which planners can't read.

**Effort:** about 15–25 PRs over months. A formula model and its storage (2–3), a generator for each step of the
engine (8–10), a harness that checks the new engine against the old one on every plan (2), the in-memory runtime in
Directus (2), sail-team's viewer (2–3), and the switch (1).

**Risks:** the two engines disagree in ways found only after freezing; the GPLv3 option goes away; the in-memory
sheets drift from the database; the volunteer maintains a generator, a formula runtime and the TypeScript that's
left.

### B. Keep the TypeScript engine, and keep everything needed to rerun it (recommended)

The engine stays as it is. Three things are added:

- **Each engine, kept by its hash.** On deploy, `backend` writes the engine it ships (one bundled file, about the size
  of the files `engineFiles()` already builds) to a `planning_engines` collection, keyed by the hash
  `platform_version` already records, unless it's there. The hook can then load any stored engine in a worker and run
  it. The engine imports nothing but itself, so an old one runs as it did.
- **Each frozen plan's inputs, kept.** When the hook works out a frozen plan's results, it saves the exact data it
  gave the engine, catalog included, as compressed JSON with the results. Rerunning is then "run engine X on input
  Y", which gives the same numbers every time. Plans frozen before this can't get back the catalog they used; they
  can only be rerun against today's.
- **The working, written down.** Each line already has an `explanation`. Give every figure a fuller one, in a
  staffer's words, with its inputs: "Revenue: $400 × 12 sailors = $4,800", "G&A share: 18% of $10,200 in direct
  costs", "Break even: 9 sailors. At 8, it's $310 short after shared costs." These are formulas as the engine's
  output, stored with the results, so a frozen plan's are frozen too.

A new endpoint reruns a plan, frozen or draft, with its own engine or today's, and returns the results without
saving them, so someone can compare. Draft results that came from an old engine already show that in sail-team
([cyc-seattle/platform#284](https://github.com/cyc-seattle/platform/issues/284)).

**Goals:**

1. _Know how it was worked out_: yes, fully, for every plan frozen from now on: the exact engine, the exact inputs,
   and a written explanation of each figure.
2. _Fast_: yes, once break-even is cheap or gone (below), and with the reads and writes work already planned in
   [cyc-seattle/platform#426](https://github.com/cyc-seattle/platform/issues/426) step 3.
3. _Simple_: yes. One more collection, one compressed file per frozen plan, no new service or runtime.
4. _Readable_: yes, as well as we write the explanations. They follow the `ui-copy` skill like the warnings do.

**What it can't do:** it doesn't recalculate only what an edit changed. With break-even fixed, it doesn't need to: the
rest of the engine takes well under a second even for a large plan.

**Effort:** about 8–11 PRs (see the draft plan). **Risks:** stored engines grow by one file per engine change (small);
the input snapshot's format must stay readable by old engines, which it does if it's exactly what that engine was
given.

### C. Other options looked at

- **Make break-even cheap, keeping its answers.** A slice's net at n sailors changes only in a few places: revenue,
  COGS and revenue charges (each a rate × price × n), the offering's share of each shared block (n ÷ the block's
  sailors), the payroll tax on that share, and indirect costs on the MTDC. The fleet and staffing checks, the
  warnings, the pools and the summaries don't change, and today's search reruns all of them. A break-even that
  works out the slice's blocks once, and then only those parts at each n, should be one or two orders of magnitude
  faster, with the same answers. Part of option B's plan.
- **Redefine break-even as a simple formula.** "Costs that don't change with sailors ÷ what each sailor brings in
  after per-sailor costs", holding each block's split at the planned enrollment. Instant, and easy for a staffer to
  check by hand. But its numbers differ from today's where offerings share a block, so it's a `feat:` and a change
  to the rules in docs/planning-engine.md.
- **pg_ivm.** Cloud SQL supports it (1.11 since September 2025). It keeps a SQL view's results up to date as tables
  change. The engine would have to be rewritten in SQL, and pg_ivm's views can't use window functions, `ORDER BY`,
  `LIMIT` or most of what the checks need. No.
- **Feldera and Materialize.** Both keep SQL results up to date as data changes. They aren't only paid services, as
  the earlier verdict said: Feldera's open-source edition is MIT and runs on one node, and Materialize's Community
  Edition is free, under the Business Source License, up to 24 GiB of memory. But each is another stateful service
  to run on GKE beside Directus, fed from Postgres's change stream, and each needs the engine in SQL. No.
- **Reactive signals, or memoizing each offering's slice.** A cache by another name. Rejected by the maintainer.
- **An audit workbook.** Export a frozen plan as an .xlsx with live formulas, for a treasurer or board to open in Excel
  or Google Sheets. Nice for explaining, but it's a generator like option A's, and it doesn't run the plan. Worth
  doing later only if someone asks for it.
- **Break-even in the browser.** sail-team could work out break-even itself when it shows the program area report.
  That moves the cost to the planner's laptop and stops recording it with the plan. No.

## Dropping break-even

Break-even is used only for the Break even column on each program area's report, and the `breakeven_above_target`
and `never_breaks_even` warnings.

**Saves:** most of the engine's time today (80–96% in the profiles), about 70 lines of engine code, and its rules in
docs/planning-engine.md. Old results keep their stored `breakeven_enrollment`, so sail-team still shows it for
plans worked out before.

**Costs:** planners lose "how many sailors does this need to pay its way", and the two warnings that flag an
offering set to lose money. Directors use that when they set prices and targets. The engine's other figures don't
replace it.

| With option                           | Effect                                                                                                  |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------- |
| A (formulas)                          | Removes the one part that's a search, but not the staffing checks or warnings, so A is still a rewrite. |
| B (keep the engine)                   | B is fast with no other engine work. Simplest of all, but planners lose the figure.                     |
| B with cheap break-even               | Same speed, and planners keep the figure. One PR more than dropping it. Recommended.                    |
| B with break-even as a simple formula | Same speed, a figure staffers can check by hand, but new numbers where blocks are shared.               |

## Draft plan for option B

In dependency order. Each `platform` PR that changes how a number is worked out is a `feat:` or `fix:`, so it
releases a new engine version, and updates docs/planning-engine.md in the same PR. Schema changes go through the
`directus-schema` and `schema-review` skills, and the maintainer agrees to new fields first.

1. **Fast break-even** (platform, 1 PR). A slice calculator that skips the checks and warnings and recomputes only
   what changes with sailors, tested to give exactly today's answers on every fixture and the e2e plan. Or, per the
   maintainer's choice, drop it or redefine it. Aim: the engine under 0.3 s on a 180-offering plan.
2. **Faster reads and writes** (platform, 1–2 PRs): [cyc-seattle/platform#426](https://github.com/cyc-seattle/platform/issues/426)
   step 3, guided by #470's timings once prod has some. Aim: a draft run under 2 s.
3. **Engines kept by hash** (platform, 2 PRs). A `planning_engines` collection (hash, release, code, created), written
   by the `backend` deploy when its engine is new; the hook loads an engine by hash into a worker.
4. **Frozen plans keep their inputs** (platform, 1 PR). The engine's input, compressed, saved with a frozen plan's
   results. The docs then say a frozen plan reruns with the catalog it was frozen with.
5. **Rerun and compare** (platform, 1 PR). An endpoint that reruns a plan with its own engine or today's and returns
   the results unsaved.
6. **Explain every figure** (platform, 2 PRs). A fuller explanation on each line, P&L figure, bonus, indirect cost
   share and break-even, in plain words with their inputs, stored with the results. Copy reviewed with `ui-copy`.
7. **Show it** (sail-team, 2 PRs). A "how this was worked out" popover on each figure in the reports, and on a frozen
   plan the engine that worked it out, with "Compare with today's engine".

Steps 1 and 2 meet the speed goal and can ship this week. Steps 3–5 close the gaps in knowing how a plan was worked
out, and step 4 should land before the 2027 plans are frozen, since a plan frozen without its inputs can't get them
back. Steps 6–7 are for planners and can follow.
