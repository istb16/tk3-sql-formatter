---
paths:
  - 'src/App.svelte'
  - 'src/lib/*.svelte'
  - 'src/lib/i18n*.js'
  - 'src/lib/constants*.js'
  - 'src/lib/settings*.js'
  - 'src/app.css'
  - 'src/main.js'
---

# UI, state, i18n and dialect list

## State management

All reactive state uses Svelte 5 runes in `App.svelte`:
- `$state` — all UI settings (dialect, casing, indent, etc.) and SQL strings
- `$derived` — `t` (translation object), `statsIn`/`statsOut`, `caseOptions`, `caseRows`
- `$effect` — two side effects: auto-format trigger (watches all options + `inputSql`) and localStorage persistence via `saveSettings()`

Settings persist to `localStorage` under the key `sql-formatter-settings`. Input/output SQL is intentionally not persisted.

## i18n

Translations live in `src/lib/i18n.js` as the `TRANSLATIONS` constant. The derived value `t = $derived(TRANSLATIONS[lang])` gives the active translation object. All UI strings go through `t`. Adding a new UI string requires entries in both `ja` and `en` objects.

## Colors and dark mode

The UI follows the OS color scheme (`prefers-color-scheme`); there is no toggle. All colors come from the `--tk-*` tokens in `src/tk-base.css`, exposed to Tailwind in `src/app.css` as `bg`, `surface`, `surface-2`, `ink`, `body`, `muted`, `line`, `line-strong`, `accent`, `on-accent`, `danger`, `success` (e.g. `bg-surface`, `text-muted`, `border-line`). Borders that outline a form control (selects, the toggle track) use `line-strong` (3:1 against the surface); `line` is for separators and panel edges. Use these instead of raw Tailwind palette colors (`slate-*`, `blue-*`) or hex values so both schemes keep working. The header and footer use `.tk-header` / `.tk-footer`, and the main buttons `.tk-btn` / `.tk-btn--quiet`.

## Narrow screens

The three-column editor (options sidebar, input, output) is the `lg` (1024px) and up layout; below that the three columns are too narrow (the title truncates and each pane is only ~260px at 768px). Below `lg` the page scrolls instead of being fixed to the viewport height: the header controls wrap (Sample / Clear / Format stay together as one row), the format options fold into a disclosure button above the editors (`optionsOpen`, closed at first and not saved), and the input and output panes stack, each `45svh` tall. Keep new layout classes mobile-first with `lg:` for the desktop form so the desktop look does not change.

## Dialects

Every dialect `sql-formatter` supports is offered, except `tsql`, which is its alias for `transactsql`. `src/lib/constants.js` holds them as `DIALECT_GROUPS` — the groups the select's `optgroup`s follow — with `DIALECTS` the same list flattened; `constants.test.js` checks the two against `sql-formatter`'s own `supportedDialects`, so adding a dialect there is all a version bump needs.

Group names come from `t.dialectGroup_<key>`, and a dialect whose name is not a product name (`sql`) from `t.dialectLabel_<value>`; `groupLabel()` / `dialectLabel()` in `src/lib/i18n.js` look them up and fall back to the `label` in `constants.js`. `normalizeDialect()` guards the value restored from localStorage, so a dialect that is no longer listed falls back to `DEFAULT_DIALECT` instead of reaching `sql-formatter`.

Only a few dialects have their own `SAMPLE_SQL`; `sampleFor()` falls back to the `sql` sample, which is plain enough to parse in every dialect. The Oracle sample uses named bind variables (`:EMPLOYEE_ID`, `:STATUS`, `:COUNTRY_ID`) — intentional, valid PL/SQL — and the BigQuery one uses `QUALIFY` and `arr[OFFSET(0)]`, which only BigQuery parses.
