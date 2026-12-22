# Arcanic Kit Claude Code plugins: guide for maintainers and agents

This repository is a Claude Code **plugin marketplace** (`.claude-plugin/marketplace.json`) that hosts the plugins themselves under `plugins/`. Users add it with `/plugin marketplace add arcanic-kit/arcanic-claude-plugins`.

## Layout

- `.claude-plugin/marketplace.json`: one entry per plugin, with a relative `source` (`./plugins/<name>`).
- `plugins/<plugin>/.claude-plugin/plugin.json`: the manifest, next to the plugin's `icon.png`. Only these go in `.claude-plugin/`; `skills/` and `agents/` sit at the plugin root.
- `plugins/<plugin>/skills/<name>/SKILL.md`: a skill, invoked as `/<plugin>:<name>`. Supporting files go in its `references/` folder and are linked from `SKILL.md`.
- `plugins/arcanic/agents/<name>.md`: a subagent.

## The plugins

| Plugin | Holds | Depends on |
|---|---|---|
| `arcanic` | What spans the kit: `add-feature`, `new-project`, the `arcanic-reviewer` agent | the five library plugins (bare names in `dependencies`, resolved in this marketplace) |
| `arcanic-mediator` | `mediator`, `migrate-from-mediatr` | nothing |
| `arcanic-result` | `result` | nothing |
| `arcanic-fluentvalidation` | `validation`, `migrate-from-fluentvalidation` | nothing |
| `arcanic-endpoints` | `endpoints` | nothing |
| `arcanic-repository` | `repository` | nothing |

A library plugin must work on its own: when a skill points to a skill of another plugin, it says which plugin, and that the skill is there only when that plugin is installed. Installing `arcanic` installs and enables its dependencies. A new library gets a plugin of its own, an entry in the marketplace, and a place in `arcanic`'s `dependencies`.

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

When a library release changes its public API (a renamed method, a new registration call, a changed default), update the matching skill in the same release cycle and bump that plugin's `version`.

## Writing skills

- The `description` and `when_to_use` decide when Claude loads a skill: name the library's types and the user's likely words. Together they are cut at 1,536 characters.
- Keep `SKILL.md` under 500 lines; move long material to `references/`.
- Code samples must compile against the current packages: copy them from the templates or the library samples, not from memory.
- State rules as rules, with the reason when it isn't obvious. Link to https://arcanic-kit.com/docs for depth rather than copying whole pages.
- A project's own `AGENTS.md` or `CLAUDE.md` overrides the plugin: skills say so.

## Checking a change

```bash
claude plugin validate . --strict
for plugin in plugins/*/; do claude plugin validate "$plugin" --strict; done
# arcanic needs its dependencies loaded with it
claude --plugin-dir ./plugins/arcanic --plugin-dir ./plugins/arcanic-mediator --plugin-dir ./plugins/arcanic-result \
       --plugin-dir ./plugins/arcanic-fluentvalidation --plugin-dir ./plugins/arcanic-endpoints --plugin-dir ./plugins/arcanic-repository
```

## Releasing

Bump `version` in the changed plugin's `plugin.json` (semver), merge to `main`, and tag `<plugin>--v<version>` (the tag form Claude Code resolves version constraints against, for example `arcanic-result--v0.2.0`). Users without auto-update run `claude plugin update <plugin>@arcanic-kit`. Never rename a published plugin.
