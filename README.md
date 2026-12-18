# Claude Code Starter (free sample)

Three plain-text files that make Claude Code behave better in your project. Copy them in, fill in
the brackets, done.

| File | What it is |
| :- | :- |
| `GUIDE.md` | 12 points on writing instructions an AI coding agent actually follows |
| `templates/CLAUDE.base.md` | A fill-in `CLAUDE.md` for any codebase |
| `skills/plan-first/SKILL.md` | `/plan-first <task>`: investigate and plan before any edit |

## Install

As a plugin, from your shell (Claude Code v2.1.292 or later):

```bash
claude plugin install project-starter --marketplace machinebout/claude-code-starter
```

Then type `/project-starter:plan-first` followed by a task.

Or by hand, with no plugin system involved:

1. Copy `skills/plan-first` to `.claude/skills/plan-first` in your project
   (or to `~/.claude/skills/` to have it everywhere).
2. Restart Claude Code and type `/plan-first` followed by a task.

Either way, copy `templates/CLAUDE.base.md` to your project root as `CLAUDE.md` and fill in the brackets.

## Free browser tools

Three single-page tools that run in your browser, with no sign-up and nothing uploaded:

- [CLAUDE.md Generator](https://machinebout.github.io/claude-md-generator/): pick your stack, tick the rules, copy a clean `CLAUDE.md` or `AGENTS.md`.
- [Permissions Builder](https://machinebout.github.io/claude-code-permissions/): build the `allow`, `ask` and `deny` rules of `settings.json` and catch rules that silently do nothing.
- [Hooks Generator](https://machinebout.github.io/claude-code-hooks/): tick the hooks you want and copy a valid `hooks` block with its scripts.
- [SKILL.md Generator](https://machinebout.github.io/skill-md-generator/): build a skill file with valid frontmatter and catch the mistakes that fail quietly.
- [Subagent Generator](https://machinebout.github.io/claude-code-subagent-generator/): build a custom subagent file with valid frontmatter and a starting system prompt.

## Good to know

This is an independent project and is not made, endorsed or supported by Anthropic. The file formats
were checked against the Claude Code documentation in December 2026, and the plugin passes
`claude plugin validate --strict` on Claude Code 2.1.337. Read the files before you use
them; they are short. This sample is free and stays free.

## The full kit

The paid kit adds two more `CLAUDE.md` templates (TypeScript web app, Python), five more skills
(`verify`, `simplify`, `/fix-issue`, `/handoff`, `/onboard`), four subagents (code-reviewer,
bug-hunter, test-writer, security-auditor), two safety hooks that block destructive shell commands
and edits to secrets and lockfiles (tested against 45 sample inputs), and a settings example that
wires it together. 19 plain-text files in total.

**Full kit (pay what you want, from $2):** https://machinebout.gumroad.com/l/claude-code-starter-kit

## License

MIT for the three files in this repository. See `LICENSE`.
