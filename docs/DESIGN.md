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

## Key decisions

**1. A wrong link is worse than a missing one.** The first version (tag `v1-cli`) matched names with `difflib.SequenceMatcher` at a 0.75 threshold and counted any substring as a full match, so a note called "AI" could match "said". I rebuilt the linker to favour precision: whole words only, longest name first, names of three letters or fewer must match case exactly, and a person's first name links only if it is capitalised and belongs to one person. When a name could mean two notes, it stays plain text and the user is told (`? 'Sam' could be Sam Okafor or Sam Patel`), with an obvious fix: add an alias. I chose this because a wrong link quietly puts a line in the wrong person's backlinks, where nobody notices it, while a missing link is reported and easy to fix.

**2. No AI or network in the core.** I could have used a language model to find people and companies in the text. I didn't, because then the same line could link differently from one run to the next, it couldn't be pinned by golden tests, and with a hosted model the note text would leave the machine. The core uses only the standard library and makes no network calls. AI is at the edge: the MCP server lets Claude call the same deterministic functions, and web research for dossiers is done by the client, not by backlinker. The cost is that some things are hand-written instead of imported, such as the frontmatter reader and the moment.js formatter, and each needs its own tests.

**3. One spec, two implementations.** The plugin has to run on Obsidian mobile, which can't run a Python process, so it needed its own linker in TypeScript. I kept the Python version as the reference and made the JSON cases in `spec/` the contract both must pass, rather than trying to share code across languages. Each case states why it exists, so a failure explains which rule broke. The process showed its value with dossier blocks: the plugin's first version of the rule still treated links inside the block as already linked, unlike the CLI. In plugin 1.0.2 the rule ("leave the block alone, and links inside it don't count") moved into the shared spec, both linkers were changed to pass it, and the plugin-only test was dropped.

**4. Every write can be undone exactly, or refused.** Writes go to a temp file in the same folder and are swapped in with `os.replace`, so a crash never leaves half a note. Before writing, the file's mtime and size are compared with what was read; if Obsidian, sync or the user changed it in between, the write is refused. Files are read and written with `newline=""`, so CRLF stays CRLF. The undo journal stores each touched file's full text before and after. If a file is unchanged since, undo restores the old text exactly. If it was edited since, undo removes only the block it added, and only when that block appears exactly once; otherwise (or for an edited file that undo would delete) it refuses and changes nothing, across every file in the step. I rejected relying on git or Obsidian's file recovery, because I can't assume either is set up for a given vault.

**5. Dossier tools demand a source.** The MCP `add_to_dossier` tool raises an error if `sources` is empty, and lists each source under `## Sources` in the person's note. I put the check in the tool, not only in the prompt, because the instructions to the model are advice and the tool's input check is enforced. The generated "From the vault" block sits between two HTML-comment markers: reruns rebuild only that block, and the linker and dossier gathering skip it, so one dossier never feeds another.

**6. Releases are tied to version files and attested.** The CLI and the plugin version separately. A `vX.Y.Z` tag publishes the CLI to PyPI through Trusted Publishing (no stored token). A bare `X.Y.Z` tag releases the plugin, because Obsidian downloads `main.js`, `manifest.json` and `styles.css` from the GitHub release whose tag equals the version in `manifest.json`. Both workflows fail if the tag doesn't match `pyproject.toml` or `manifest.json`. From plugin 1.0.1 on, the release workflow attests the three files with `actions/attest`, so anyone can check with `gh attestation verify` that they were built from this repo.

## Limitations and known gaps

- **The shared spec covers the linker and dates, not everything that is duplicated.** The section insert, the per-line capture rules (task prefixes, bullets, time stamps) and daily-note template rendering also exist in both languages. `insert.test.ts` mirrors `tests/test_notes.py` by hand, and the rest has no cross-language test, so those parts can drift apart without a test failing.
- **Aliases are read two different ways.** The CLI uses its own small frontmatter reader (the first 16 KB of each note, the list and scalar forms Obsidian writes); the plugin uses Obsidian's metadata cache. The spec feeds aliases in directly, so a YAML form the two read differently isn't caught.
- **English only.** Due-date phrases are English, and the Python moment formatter only knows English month and day names. A daily-note format with month names in another language won't match.
- **The plugin does less than the CLI.** It captures only to today's note, has no `--to`, triage, dossiers or `exclude` setting, and its captures can't be taken back with `bl undo` (the "Link mentions" command can be undone with the editor's undo).
- **A capture is atomic per file, not across files.** If the second of two writes fails, the first stays. It is still recorded, so `bl undo` can take it back.
- **Conflict detection compares mtime and size.** An edit that keeps the same size and lands within the file system's timestamp resolution would not be detected.
- **The journal keeps full copies of note text** (before and after, for the last 100 operations) in `journal.jsonl` under the state folder (by default `~/.local/state/backlinker/`), outside the vault. Undo only goes backwards, one step at a time; there is no redo.
- **`add_to_dossier` checks that a source is given, not that it supports the fact.** Sources are listed per call under `## Sources`, not attached to each line.
- **No performance numbers.** There is an mtime cache for the index, but no benchmark on a large vault in the repo.

## What I'd do differently, or next

- **Smaller commits.** The v2 rebuild landed as one commit with 246 tests, followed by one more for the plugin, CI and README. Most commits were made with an AI coding agent (the `Co-Authored-By` trailers show it). The golden spec made that output checkable, but a reviewer can't follow the reasoning from the history. Next time I'd commit one module with its tests at a time.
- **Move the rest of the duplicated logic into `spec/`.** Section insert, capture-line rules and template rendering should be JSON cases that both suites run, like the linker.
- **Catch Windows encoding bugs before CI does.** Two fixes (`f640045`, `ac82f15`) were text reads without `encoding="utf-8"`, which failed only in the Windows CI jobs. Running pytest under Python's `-X warn_default_encoding` with `EncodingWarning` as an error would catch them on any machine. Tried today, it fails 17 tests, all from `read_text()` calls in the tests themselves; none come from `backlinker/`.
- **Test the frontmatter reader against Obsidian's parser**, using a fixture set of notes that both read.
- **Bring the plugin closer to the CLI**: capture to another day, `--to`, and the `exclude` setting.
- **Tie each researched fact to its source line by line**, instead of one source list per call.
