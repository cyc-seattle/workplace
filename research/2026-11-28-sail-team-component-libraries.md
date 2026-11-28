# Component libraries for Sail Team

Sail Team looks plain and dated, and most of its work is data entry. Two goals: look like the new public website
(csc-website), which it should eventually match, and have solid tables and forms that are easy to edit. This compares
shadcn, which Sail Team uses today, with five alternatives, by building the same screen in each.

## How it was compared

Each mock built Sail Team's Inventory › Assets screen with the same made-up fleet. Every mock was themed to
csc-website's tokens from `src/styles/global.css`: Lato, navy `#232a5c`, signal red `#d42a2f`, the `#f1f5f8` tint,
6px corners, and the card shadow. The screen had:

- a navy sidebar
- a table grouped by kind, with totals
- sorting and row selection, with a bulk "Move to…"
- inline editing of every column type
- held edits, with an "N unsaved changes" bar and Save/Discard
- a negative-value error
- an Edit asset form with a date picker, a combobox, a money field and validation
- a phone layout

Each used only free, MIT or Apache parts, at the current major version on 2026-11-28. Playwright drove the editing
screenshots with real clicks and keys.

## What we learned

**Once themed, they look nearly the same.** With the website's font, colours, corners and shadow, the six screens are
hard to tell apart at a glance. Sail Team looks dated because of its tokens: Inter, a black primary button, a neutral
grey page. The library isn't the cause. Moving Sail Team to the website's tokens gets most of the visual match with any
library.

**No free library gives a finished editable table.** Every option needed hand-built held edits and an unsaved-changes
bar. Only two grids edit cells out of the box, AG Grid and MUI X, and their free tiers lack grouping. The other four
needed a hand-built editing layer of 200 to 430 lines.

| Option                                | Theme                            | Grouping and totals   | Cell editing              | Keyboard grid       | Phone pinned column | JS gzip | Behind a paid tier                                              |
| ------------------------------------- | -------------------------------- | --------------------- | ------------------------- | ------------------- | ------------------- | ------- | --------------------------------------------------------------- |
| shadcn (Base UI) + TanStack Table 9   | ~45 lines, Tailwind tokens       | free                  | hand-built, ~265 lines    | hand-built          | yes                 | 263 KB  | nothing                                                         |
| shadcn + AG Grid Community 36         | ~135 lines, tokens in TS and CSS | faked, can't collapse | built in, with undo       | full                | yes                 | 490 KB  | grouping, batch editing, searchable select, clipboard           |
| Mantine 9 + mantine-datatable         | ~75 lines, tokens in TS          | hand-built            | hand-built, ~200 lines    | none                | yes                 | 207 KB  | no free editable table supports Mantine 9                       |
| MUI 9 + MUI X Data Grid               | ~230 lines                       | none (Premium)        | built in, with validation | full                | no (Pro)            | 378 KB  | grouping, pinning, multi-column sort, more than 100 rows a page |
| Ant Design 6                          | ~135 lines, tokens in TS         | tree rows             | hand-built, ~430 lines    | partial             | yes                 | 376 KB  | pro-components' editable table isn't on antd 6 yet              |
| React Aria Components 1.22 + Tailwind | ~80 lines, Tailwind tokens       | tree rows             | hand-built, ~300 lines    | full ARIA tree grid | yes                 | 229 KB  | HeroUI's DataGrid is Pro                                        |

### Notes on each

- **shadcn + TanStack Table.** It's the only option that met the whole spec with nothing paid.
  - TanStack Table's grouping and aggregation give the group rows and totals.
  - Tokens are one Tailwind block, the same shape as the website's.
  - Costs:
    - The editing layer and grid keyboard navigation are ours to keep.
    - TanStack Table 9 changed its API from the v8 that shadcn's data-table docs use.
    - Lato has no 500 weight, so every shadcn `font-medium` needs changing.
- **AG Grid Community.** It has the most spreadsheet-like editing: Tab, Enter, F2, undo, and Excel-style movement.
  - Behind its Enterprise licence: grouping, held edits (batch editing), the searchable select editor, and clipboard
    paste.
  - Its theme lives in TypeScript, so the tokens are kept twice.
  - It's the heaviest option.
  - New object props on each React render silently wipe its undo history. Every grid option must be memoised.
- **Mantine.** It has the easiest theme and the best form kit: money input, date picker, combobox and validation.
  - Its table ecosystem lags: mantine-react-table is stuck on Mantine 6/7, and mantine-datatable has no editing.
  - Tokens live in TypeScript. Tailwind can read Mantine's CSS variables, but not the other way round.
- **MUI.** Its grid is the most capable free grid, with real cell editing, validation and an ARIA grid.
  - The free tier lacks grouping, pinned columns and multi-column sort, and caps paging at 100 rows.
  - It took the most theme work to stop looking like Material. Menus, the calendar and icons still read as Material.
  - With Tailwind it needs a layer-order fix, or Tailwind's reset wipes MUI's spacing.
- **Ant Design.** Its form kit is complete and it can be themed a long way.
  - The pro editable table supports only antd 4 and 5, so the editing was all hand-built, the largest layer of the six.
  - Its theme can't read CSS variables, because it works out colour shades in JS. Navy as primary gave muddy
    selected-state colours.
- **React Aria + Tailwind.** It has the best accessibility: the table is a real ARIA tree grid with arrow keys,
  sort announcements and selection.
  - Tokens carry over from the website almost word for word.
  - Adobe's starter hard-codes blue and grey in class strings, so re-theming meant editing 15 files.
  - It has no editable cells and no pinning: ~300 hand-built lines.
  - HeroUI v3, built on it, would give the same table prebuilt. Its editable DataGrid is a paid Pro feature.

## Recommendation

**Stay on shadcn and Base UI, move to TanStack Table 9, and build the editable table once, as Sail Team's own shared
component.** Make the visual change by moving Sail Team's tokens to the website's.

Why:

- It met every part of the spec free, and its grouping and totals are real.
- It's the smallest jump from what Sail Team runs today, and agents keep editing component source rather than
  fighting a theme API. That was the 2026-11-01 reason for choosing shadcn ([2026-11-01-ux-framework.md](2026-11-01-ux-framework.md)),
  and the mocks bore it out: Mantine, MUI and Ant each keep the brand colours a second time in TypeScript.
- The website and Sail Team can share one Tailwind `@theme` token file. With MUI, Mantine or Ant, one side would have
  to be generated from the other.
- The cost, ~265 lines of editing and keyboard code, is about what every other option also needed. Here it isn't
  boxed in by a paid tier.

Runner-up: **React Aria Components**, if screen-reader use of big tables matters more than speed of change. Its grid is
the most accessible, and Base UI has no table at all. Mixing RAC's Table into shadcn for grids only is possible, since
both are headless and Tailwind-styled.

Rejected:

- **AG Grid and MUI X.** Their free tiers stop at the features a data-entry app needs next: grouping, held edits,
  paste, pinning. Their paid tiers are per-developer, recurring licences.
- **Mantine and Ant.** Good kits, but no free editable table on their current versions, and tokens kept twice.

## Sources

- Mocks and screenshots, built 2026-11-28 (scratch, not kept).
- Package versions and peer dependencies from the npm registry on 2026-11-28.
- [AG Grid Community vs Enterprise](https://www.ag-grid.com/react-data-grid/community-vs-enterprise/)
- [MUI X licensing](https://mui.com/x/introduction/licensing/)
- [React Aria Table](https://react-aria.adobe.com/Table)
- [HeroUI Table](https://www.heroui.com/docs/react/components/table)
- [TanStack Table](https://tanstack.com/table)
- [adobe/react-spectrum#9002](https://github.com/adobe/react-spectrum/pull/9002) (EditableCell, Spectrum 2 only)
