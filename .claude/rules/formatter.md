---
paths:
  - 'src/lib/formatter*.js'
  - 'src/lib/dialect-syntax.js'
  - 'src/lib/sql-lexer.js'
  - 'src/lib/line-tree.js'
  - 'src/lib/templates.js'
---

# Formatting pipeline and template placeholders

## Formatting pipeline

`doFormat()` in `App.svelte` delegates to `formatSql()` in `src/lib/formatter.js`, which calls `sql-formatter`'s `format()` and then post-processes the result. `formatter.js` only wires the steps together; each one lives in its own module:

| Module | What it owns |
|--------|--------------|
| `src/lib/dialect-syntax.js` | The `SYNTAX` table — what a literal or comment looks like in each dialect — and `syntaxFor()` |
| `src/lib/templates.js` | `maskTemplates()` / `unmaskTemplates()` / `templateParamTypes()` for `ignoreTemplates` |
| `src/lib/sql-lexer.js` | `lexLines()`, which marks the lines that must be left alone |
| `src/lib/line-tree.js` | `parseTree()` and `render()` — the tree and the join decision |

sql-formatter encodes the block structure of a statement in its indentation, so `parseTree()` parses the output back into a tree of lines: a node owns the lines indented deeper than itself, plus the closing line that follows them at its own indent (`)` or `END`). `render()` then walks the tree and decides per node whether to join it onto one line or leave it expanded. Because a node is only ever joined as a whole, a block's opening line, body and closing line always move together, and an inner block is considered even when the block around it stays expanded.

A node is joined when:

- **Compact mode** (`compactLists`) is on and the joined line, indent included, fits within `expressionWidth`. Long lines that sql-formatter itself could not split are left alone.
- Or the node is a function call that sql-formatter broke on a keyword that only looks like a clause (`EXTRACT(YEAR FROM d)`, `SUBSTRING(s FROM 1 FOR 2)`, `CAST(x AS INT)`, `POSITION(a IN b)`), and the argument list itself fits within `expressionWidth`. These are rejoined in both modes. Only the argument list is measured, not the indent or the rest of the line, so a short call is kept together however deeply it sits — the resulting line may then be wider than `expressionWidth` — while a genuinely long one keeps the wrapping sql-formatter chose for it.

Widths are counted in display columns: a tab in the indent counts as `tabWidth` columns, and a full-width (East Asian Wide) character such as a kanji counts as two.

A node is never joined when its lines contain a line comment, a line that belongs to a multi-line string literal, quoted identifier or block comment, or a CTE opener (`name AS (`) — CTE bodies stay expanded whatever the width. `lexLines()` lexes the whole sql-formatter output in one pass, carrying the in-string / in-comment state across lines, so the middle lines of a long literal (which contain no quote of their own) are recognised too. It knows `'`, `"`, `` ` ``, bracketed identifiers (`[…]` with `]]` as an escaped `]`, in `sqlite`/`transactsql`), BigQuery's triple quotes (`'''…'''`, `"""…"""`), dollar-quoted strings (`$$…$$` and `$tag$…$tag$` in `postgresql`/`snowflake`/`clickhouse`/`duckdb`; the tag is ASCII word characters and may start with a digit, as in sql-formatter, which reads strings before parameters and variables, so `$1$…$1$` is a string even where `$1` is a parameter or `$name` a variable), backslash escapes where the dialect has them (MySQL family, `bigquery`, `hive`, `spark`, `sql`, Snowflake `'…'`, `E'…'` in `postgresql`/`duckdb`), raw strings in which a backslash escapes nothing (`R`/`B`/`RB`/`BR` prefixes in `bigquery`, `R`/`X` in `spark`, both on `'` and `"`; the hex and bit strings `X'…'` in `sql` and `B'…'`/`X'…'` in the MySQL family, on `'` only — `rawPrefixes` is keyed by quote character; BigQuery's triple-quoted raw strings still take escapes, as in sql-formatter), Oracle's `q'[…]'` strings in `plsql` (`qStrings`: delimiter pair `[]`/`()`/`{}`/`<>` or any other non-space character on both sides, a `'` inside does not close it; like sql-formatter, it only counts when it closes on the same line) and nested block comments (`postgresql`, `transactsql`, `db2i`, `duckdb`). The dialects needing none of this are left out of `SYNTAX` and take `DEFAULT_SYNTAX`. `formatter.test.js` keeps the table honest without restating it: for each feature it probes sql-formatter itself with a snippet that only survives where the dialect has the feature, then asserts `formatSql()` gets that dialect right — so a dialect added to `DIALECTS` without its `SYNTAX` entry fails there rather than silently taking the defaults. Most features are also checked in the other direction (`withoutIt`: a snippet that parses where the dialect lacks the feature and that the feature would misread — a literal ending in `\`, `R'it\'s--x'`, `$a$x`, `m['k]']`, `q'+it's+'--x'`), since switching one on where it does not belong leaves a string open or ends one early for the lexer. Some rules cannot be observed through `formatSql()` because sql-formatter's output never produces the input they guard against: it writes a non-prefix identifier apart from the following string (`abr 'x'`, MySQL `X "x"`) so the raw-prefix boundary and the quote restriction on MySQL's raw prefixes are kept for safety but no test fails if they are loosened.

The line-comment prefixes are per dialect, following sql-formatter's `lineCommentTypes` (the `SYNTAX` table in `dialect-syntax.js`): `--` everywhere, `#` in `mysql`, `mariadb`, `tidb`, `singlestoredb`, `bigquery`, `clickhouse`, `n1ql`, and `//` in `snowflake`. `#` must not be treated as a comment elsewhere because PostgreSQL uses `#>` and `#>>` as JSON operators.

## Template placeholders

With the `ignoreTemplates` option (the "Ignore template syntax" toggle), SQL carrying dbt / Jinja expressions (`{{ ref('orders') }}`) or MyBatis parameters (`#{id}`, `${raw}`) is formatted instead of failing to parse, and each placeholder's text comes through untouched — no case folding and no re-spacing inside. Statement blocks such as `{% if %}` are out of scope: a statement carrying one is not valid SQL on its own.

The template engine runs before the SQL is parsed, so `maskTemplates()` finds placeholders in the raw text wherever they sit — inside a SQL string literal or comment too — and swaps each one for a mask token (`<sentinel><index>___<sentinel>`) before `format()` runs. They cannot be left to sql-formatter's `paramTypes`: it settles strings and line comments first, so a quote inside `'{{ var('d') }}'` would end the SQL string, and in the MySQL family the `#` of `#{id}` would open a comment. Details:

- The sentinel is the first Private Use Area character (U+E000 onward) the SQL does not contain, so it never clashes with the input. Only if every one of them is taken is the SQL formatted unmasked.
- A placeholder is masked together with the identifier characters (letters, digits, `_`, `$`) and any other placeholders glued to it, so `log_${month}`, `{{ prefix }}orders` or `{{ a }}{{ b }}` is one token. Masked on its own, sql-formatter would put a space inside the name. A `$` that opens the next `${...}` is not taken as an identifier character.
- Each mask is padded with `_` to the length of the text it replaces, so sql-formatter's own `expressionWidth` decisions are the same as for the real text.
- The end of a `{{ ... }}` is found by `jinjaEnd()`, which skips quoted strings (with backslash escapes) and bracket nesting, so `{{ var('x', '}}') }}` and `{{ {'a': {'b': 1}} }}` are one placeholder. One that never balances falls back to its first `}}`; one with no `}}` at all is left as SQL. Two bounds keep that scan from being quadratic: once one `{{` has no `}}` after it, no later `{{` can have one either, so later ones are not scanned again; and the search for a `}}` at depth 0 stops `JINJA_LOOKAHEAD` (1024) characters past the first `}}`, since that is where the real close sits in the cases the depth tracking is for. An expression whose close is further away than that ends at its first `}}`, and the rest is read as SQL.
- Only a `#{...}` / `${...}` that closes on its own line is masked, so a MySQL comment starting with an unclosed `#{` stays the comment it is rather than becoming a parse error. A `#{...}` that *does* close is treated as a placeholder even where the dialect would have read the whole line as a comment — with the option on, that is what the user is asking for. (A closed `#{...}` after a `#` that already opened a comment stays inside that comment.)
- The mask is passed to sql-formatter as a `custom` parameter. sql-formatter replaces `paramTypes` one field at a time, so `templateParamTypes()` appends the dialect's own `custom` rules (ClickHouse `{id:UInt64}`, SQLite `$name`) to keep them working.

`unmaskTemplates()` puts the original text back byte-for-byte before the output is read again and returns where each masked span now sits. `lexLines()` skips exactly those ranges, even one that starts on the character after a backslash escape (`'C:\{{ dir }}'`), so neither a `#` that opens one nor a quote or `--` inside it is taken for SQL, and lexing agrees with how sql-formatter read the statement; a placeholder that runs over several lines marks the lines it covers as spanning, which keeps them from being joined.
