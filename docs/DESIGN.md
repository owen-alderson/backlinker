# Design notes

backlinker takes one line of text and adds it to today's Obsidian daily note, with `[[links]]` to notes that already exist in the vault. It ships as a Python CLI (`bl`), an MCP server so Claude can do the same, and an Obsidian plugin that runs the same linking rules on desktop and mobile.

## Architecture

**Python core (`backlinker/`).** The core uses only the standard library.

- `vaults.py` finds the vault from Obsidian's own vault list (`obsidian.json`) and reads its daily-note, template and Periodic Notes settings, so there is nothing to configure.
- `index.py` lists every note with its `aliases` and tags from frontmatter, with an mtime cache so repeat runs only re-read changed files.
- `linker.py` turns plain text into links (rules below).
- `capture.py` plans every edit a capture makes (daily note, `--to` notes) without writing, so `--dry-run` is the same code path, then `apply()` writes them and records one undo step.
- `safewrite.py` and `journal.py` handle atomic writes, conflict checks and undo.
- `triage.py` empties `Inbox.md` one line at a time through the same capture code.
- `dossier.py` and `guests.py` gather what the vault says about a person into a marked block in their note, and match an event's guest list against person notes.
- `dates.py` formats daily-note names like moment.js (which Obsidian uses) and reads a small set of English date phrases for due dates.

**MCP server (`mcp_server.py`).** A thin layer over the same functions: `capture`, `preview_links`, `find_note`, `dossier`, `guest_list`, `add_to_dossier`, `undo_last`. It is an optional extra (`backlinker[mcp]`), so the CLI keeps zero dependencies.

**Obsidian plugin (`plugin/`).** A TypeScript port of the linker, the date phrases and the section insert, plus a capture modal with a live preview and a "Link mentions" editor command. It reads notes and aliases from Obsidian's metadata cache instead of the file system.

**Keeping the two in sync.** The linker exists twice, in `linker.py` and `linker.ts`. Neither is generated from the other. Instead, both run the same golden test files in `spec/`: `linker-cases.json` (input text, expected output, expected ambiguities and the reason for each case) and `date-cases.json`. If a rule changes in one language and in the spec, the other language's suite fails until it catches up. A third file, `moment-cases.json`, is generated from moment.js itself by `plugin/scripts/moment-cases.mjs`; the Python formatter must reproduce all of it.

## Testing

- **pytest: 280 tests**, run on Linux, macOS and Windows with Python 3.11 and 3.13 in CI. They run offline against temporary vaults; an autouse fixture redirects the config, cache, journal and Obsidian vault list so tests never touch the real ones.
- **vitest: 110 tests**: 94 in `spec.test.ts` (the shared linker and date cases plus one dossier-block test) and 16 in `insert.test.ts`.
- The shared spec holds 51 linker cases, 3 whole-document cases, 24 due-date cases and 15 `--date` cases. Both suites run all of them.
- One pytest test checks the Python moment formatter against 1,590 cases generated from moment 2.31.0.
- Both release workflows run the tests again before publishing.
