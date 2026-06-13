# Contributing

Thanks for helping improve these cheatsheets! Corrections, new snippets, and whole new
cheatsheets are all welcome.

## The one rule

**Dense and correct beats long and vague.** These are reference sheets, not tutorials. Favor
runnable code, tables, and short explanations over prose.

## How to contribute

1. **Fork** and create a branch.
2. **Edit or add** a cheatsheet in [`/cheatsheets`](./cheatsheets), matching the existing style:
   - Lead with code; explain in one or two lines.
   - Use tables for comparisons.
   - Call out the gotcha — the thing that actually trips people up.
3. **Verify any code you add actually runs** on a current Python (3.10+).
4. **Open a PR** with a short note on what you changed and why.

## Style rules

- No marketing language. State what a tool does and when to use it.
- Link to canonical docs, not blog reposts.
- Keep examples minimal — strip anything not needed to make the point.
- Prefer modern, current APIs (e.g. SQLAlchemy 2.0 style, `list[int]` typing).

## What gets declined

- Outdated patterns presented as current.
- Untested code.
- Walls of prose that belong in a tutorial, not a cheatsheet.

By contributing, you agree your contributions are released under the repo's
[MIT license](./LICENSE).
