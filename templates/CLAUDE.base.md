# CLAUDE.md

<!-- Copy this file to your project root as CLAUDE.md and fill in the brackets.
     Delete every line you do not need. Short files get followed; long files get skimmed. -->

## What this is
[Two sentences: what the project does and who uses it.]

## Commands
```bash
[install command]
[run locally]
[run all tests]
[run ONE test file, e.g. npm test -- path/to/file.test.ts]
[lint]
[type-check]
```

## Layout
- `[src/...]` - [what lives here]
- `[tests/...]` - [how tests are organized]
- `[generated/...]` - generated, never edit by hand; regenerate with `[command]`

## Conventions
<!-- Only what differs from the language's defaults. Give the reason with each rule. -->
- [e.g. All database access goes through `db/queries.ts`, because raw queries skip the tenant filter.]
- [e.g. Errors are returned as `Result` values, not thrown, so callers must handle them.]

## Traps
<!-- Things that have actually gone wrong. One line each: the trap, what to do instead. -->
- [e.g. `npm test` needs the local database running: start it with `docker compose up -d db` first.]

## How to work here
- Read the code a change touches before editing it, and match the style of the surrounding file.
- Keep changes to what was asked. If you notice something else worth fixing, mention it instead of doing it.
- When a request could mean two different pieces of work, ask one question before starting. For small details, pick the sensible option and say what you chose.
- Do not add a dependency without asking.
- Ask before anything hard to undo: deleting files you did not create, migrations, force pushes, anything that touches production or sends messages to other people.

## Definition of done
Before reporting work as finished:
1. Lint and type-check pass.
2. Tests for the touched files pass, and new behavior has a test.
3. You ran the changed code path once for real.
4. Your summary says what you verified, what you did not, and anything you left unfinished.

Never make a check pass by skipping it, deleting it or weakening an assertion. If a check was already failing, say so.
