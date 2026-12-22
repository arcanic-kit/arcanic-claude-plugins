# Arcanic Kit Claude Code plugins: guide for maintainers and agents

This repository is a Claude Code **plugin marketplace** (`.claude-plugin/marketplace.json`) that hosts the plugins themselves under `plugins/`. Users add it with `/plugin marketplace add arcanic-kit/claude-plugins`.

## Layout

- `.claude-plugin/marketplace.json`: one entry per plugin, with a relative `source` (`./plugins/<name>`).
- `plugins/arcanic/.claude-plugin/plugin.json`: the manifest. Only the manifest goes in `.claude-plugin/`; `skills/` and `agents/` sit at the plugin root.
- `plugins/arcanic/skills/<name>/SKILL.md`: a skill, invoked as `/arcanic:<name>`. Supporting files go in its `references/` folder and are linked from `SKILL.md`.
- `plugins/arcanic/agents/<name>.md`: a subagent.

## Where the content comes from

The skills are written for people **using** the libraries, from these sources of truth. Update the skill when its source changes:

| Skill | Source |
|---|---|
| `add-feature` and its `references/` | Each template's `AGENTS.md` and code in https://github.com/arcanic-kit/Templates |
| `new-project` | `templates.json` and the README of the Templates repository |
| `mediator`, `result`, `validation`, `endpoints`, `repository` | Each library's README and https://arcanic-kit.com/docs |
| `migrate-from-mediatr` | https://arcanic-kit.com/docs/coming-from-mediatr |
| `migrate-from-fluentvalidation` | https://arcanic-kit.com/docs/fluentvalidation/migrating |
| `arcanic-reviewer` agent | The "Conventions" and "Things to avoid" sections of the templates' `AGENTS.md` |

When a library release changes its public API (a renamed method, a new registration call, a changed default), update the matching skill in the same release cycle and bump the plugin's `version`.

## Writing skills

- The `description` and `when_to_use` decide when Claude loads a skill: name the library's types and the user's likely words. Together they are cut at 1,536 characters.
- Keep `SKILL.md` under 500 lines; move long material to `references/`.
- Code samples must compile against the current packages: copy them from the templates or the library samples, not from memory.
- State rules as rules, with the reason when it isn't obvious. Link to https://arcanic-kit.com/docs for depth rather than copying whole pages.
- A project's own `AGENTS.md` or `CLAUDE.md` overrides the plugin: skills say so.

## Checking a change

```bash
claude plugin validate . --strict
claude plugin validate ./plugins/arcanic --strict
claude --plugin-dir ./plugins/arcanic     # then try the skill on a copy of a template
```

## Releasing

Bump `version` in `plugins/arcanic/.claude-plugin/plugin.json` (semver), merge to `main`, and tag `arcanic-v<version>`. Users without auto-update run `claude plugin update arcanic@arcanic-kit`. Never rename a published plugin.
