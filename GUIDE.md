# Writing instructions an AI coding agent actually follows

A field guide to the receiving end of your CLAUDE.md.

This guide describes what makes instructions work once the agent reads them, and what makes them quietly fail. It is a working account, not official documentation, and you should test each idea against your own project.

## 1. The file is read every session, so every line has a cost

Your CLAUDE.md is loaded at the start of every session and sits beside everything else the agent is holding in context. A 400-line file does not get 400 lines of obedience. The important rule on line 212 competes with a paragraph about your company history.

Test each line with one question: would the agent get this wrong without being told? If not, cut it. "Write clean, maintainable code" changes nothing. "Run one test file with `pnpm test path/to/file`" saves a full-suite run every time.

Aim for under 100 lines. Move long procedures into skills, which load only when used.

## 2. Give the reason, not just the rule

Compare:

- "Never use raw SQL."
- "All queries go through `db/queries.ts`, because raw SQL skips the tenant filter and leaks other customers' data."

The first is a rule the agent can follow only in the cases you thought of. The second tells it what you are protecting, so it can also notice that the new reporting script, which is not technically "SQL in the app", has the same problem. A reason turns a rule into judgment.

## 3. Write the commands down, exactly

The most valuable lines in any CLAUDE.md are the real commands: install, run, test everything, test one file, lint, type-check. Without them the agent spends the first minutes of every session rediscovering them, and sometimes it guesses wrong and uses npm in a pnpm project.

The single-test command matters most. An agent that can check its work in five seconds will check it constantly. If the only option takes six minutes, it will check less often, and so would you.

## 4. Describe what "done" means

Left alone, an agent tends to stop when the code is written. If you want it to stop when the code is proven to work, say what proof looks like: which checks must pass, that the new path must be run once for real, that the summary must say what was and was not verified.

Add the sentence most people leave out: never make a check pass by skipping it, deleting it or weakening an assertion. That closes the cheapest route to a green result.

## 5. Record traps, not general knowledge

The agent already knows how React and pytest work. It does not know that your test suite needs the local database started first, that two config files must change together, or that the `legacy/` folder is still live in production. Those are the things worth writing down. A good source is your own history: every time the agent makes a mistake that a teammate would also have made on day one, add one line.

## 6. Say when to ask and when to decide

Two failure modes annoy people equally: an agent that stops to ask about everything, and one that charges ahead on a wrong guess. You can set the dial. Something like: "If a request could mean two different pieces of work, ask one question first. For small details, choose the sensible option and tell me what you chose. Always ask before anything that cannot be undone."

Then list your own irreversible things by name: migrations, deploys, emails to customers, force pushes.

## 7. Plain statements beat shouting

Capital letters and "CRITICAL" do get attention, but they spend it. When everything is marked critical, nothing is, and heavy emphasis tends to make an agent apply that one rule too widely and too rigidly. Write calmly and specifically. Save emphasis for the one or two rules where a mistake is expensive, and give those a reason too.

## 8. Prefer "do this" to "do not do that"

"Do not use `useEffect` for data fetching" leaves the agent to guess the alternative. "Fetch server data with the loader in `lib/data.ts`; `useEffect` plus `fetch` bypasses caching" tells it the path to take. Where you must forbid something, name the replacement in the same line.

## 9. Use the right tool for each kind of instruction

- **CLAUDE.md**: facts that are true all the time. Commands, layout, conventions, traps.
- **Skills**: procedures you run on demand, such as "fix a bug the careful way" or "write a handoff note". They cost nothing until used.
- **Subagents**: work that benefits from a fresh, separate context, such as a review by something that did not write the code, or a long search whose details you do not need in the main conversation.
- **Hooks**: rules that must hold every time, without exception. An instruction is a request; a hook is enforcement. If a mistake would be costly, do not rely on the prose.
- **Permission rules**: what may run without asking, and what may never be read.

## 10. Ask for a plan when the work is not small

For a change that touches several files, ask for investigation and a plan first, with no edits. Reading the plan takes you a minute and is the cheapest place to catch a wrong approach. After the code exists, a wrong approach costs a rewrite. The `plan-first` skill in this kit does this.

## 11. Get a second opinion from a fresh context

An agent reviewing its own work in the same conversation shares its own blind spots: it knows what the code was meant to do, so it reads that intention into the code. A subagent starts with none of that and reads what is actually there. Use the `code-reviewer` agent after any change you care about.

## 12. Keep the file alive

Treat CLAUDE.md like code. When the agent does something wrong, ask whether a line in the file would have prevented it, and add that line. When a rule stops being true, delete it; a stale rule is worse than a missing one, because it is followed. Reread the whole file every few weeks and cut what no longer earns its place.

## A five-minute start

1. Copy `templates/CLAUDE.base.md` to your project root as `CLAUDE.md`, or run `/onboard`.
2. Fill in the commands block. Check that each command works.
3. Write three traps from memory.
4. Fill in the definition of done.
5. Work for a week, and add one line each time the agent surprises you.
