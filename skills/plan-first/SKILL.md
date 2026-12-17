---
name: plan-first
description: Investigates the codebase and writes a concrete implementation plan for a feature or change, without editing any files. Use for work that touches several files or has more than one reasonable approach.
argument-hint: [what to build or change]
disable-model-invocation: true
---

Plan this change before any code is written: $ARGUMENTS

Do not edit, create or delete files in this pass.

1. **Restate the goal** in one or two sentences, including what "done" looks like from the user's side. If the request can be read two ways and the readings lead to different work, ask one question now and stop.
2. **Read before deciding.** Find the code this touches: entry points, the data model, the nearest existing feature that does something similar, and its tests. Open the files; do not plan from file names.
3. **Choose one approach** and say why in a sentence. Mention an alternative only if it is a real contender, with the trade-off that decided it.
4. **Write the plan** as ordered steps. Each step names the file, what changes in it, and how that step is checked. Reuse existing helpers and patterns by name.
5. **List the risks**: data migrations, public API or schema changes, anything hard to undo, places where behavior for existing users changes.
6. **List what is out of scope**, so nearby cleanup does not creep in.

Keep the plan under one page. End by asking for a go-ahead, and name the single decision you most want confirmed.
