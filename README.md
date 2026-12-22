# Arcanic Kit plugins for Claude Code

[Claude Code](https://code.claude.com) plugins for [Arcanic Kit](https://arcanic-kit.com), the building blocks for Clean Architecture, DDD and CQRS in .NET. Documentation: [arcanic-kit.com/docs/claude-code](https://arcanic-kit.com/docs/claude-code).

With the `arcanic` plugin, Claude writes code the way Arcanic Kit apps are built. An endpoint receives the request and a validator checks it. A command handler then changes the aggregate through a repository and returns a `Result`, and the endpoint turns that result into the right HTTP response. Claude also follows your app's architecture: vertical slice, clean architecture or modular monolith.

## Install

In Claude Code:

```
/plugin marketplace add arcanic-kit/claude-plugins
/plugin install arcanic@arcanic-kit
```

Or from a terminal:

```bash
claude plugin marketplace add arcanic-kit/claude-plugins
claude plugin install arcanic@arcanic-kit
```

Update later with `claude plugin update arcanic@arcanic-kit`, or turn on auto-update for the marketplace under `/plugin` → **Marketplaces**.

### For a team

To have Claude Code offer the plugin to everyone who opens your repository, commit this in `.claude/settings.json` (projects started from a [template](https://github.com/arcanic-kit/Templates) already have it):

```json
{
  "extraKnownMarketplaces": {
    "arcanic-kit": {
      "source": { "source": "github", "repo": "arcanic-kit/claude-plugins" }
    }
  },
  "enabledPlugins": {
    "arcanic@arcanic-kit": true
  }
}
```

## What's in the `arcanic` plugin

| Skill | Use it to |
|---|---|
| `/arcanic:add-feature` | Add a use case (endpoint, validator, command or query, domain rule, repository query, event, tests) in your app's architecture |
| `/arcanic:new-project` | Start a new Web API from one of the [templates](https://github.com/arcanic-kit/Templates), renamed to your project |
| `/arcanic:migrate-from-mediatr` | Move a codebase from MediatR to Arcanic.Mediator |
| `/arcanic:migrate-from-fluentvalidation` | Move a codebase from FluentValidation to Arcanic.FluentValidation |
| `arcanic:mediator`, `arcanic:result`, `arcanic:validation`, `arcanic:endpoints`, `arcanic:repository` | Library references Claude loads when your code uses the library |

You don't have to type the skills: Claude picks them up when a request matches ("add an endpoint to cancel an order", "replace MediatR"). Type them to be explicit.

The plugin also has an **`arcanic-reviewer`** agent. It reviews your changes against the kit's conventions: `Result` for expected failures, one save per command, events after the save, logic-free endpoints, and layer and module boundaries. Ask Claude to "review my changes with the arcanic-reviewer agent".

If your project has an `AGENTS.md` or `CLAUDE.md` (every template has one), its conventions take precedence over the plugin's defaults.

## Develop

Try a plugin without installing it:

```bash
claude --plugin-dir ./plugins/arcanic
```

Edit a skill, then run `/reload-plugins` in the session. Validate before opening a pull request (CI runs the same commands):

```bash
claude plugin validate . --strict
claude plugin validate ./plugins/arcanic --strict
```

Repository layout:

```
.claude-plugin/marketplace.json     the marketplace: lists the plugins
plugins/arcanic/
  .claude-plugin/plugin.json        the plugin's manifest (name, version, description)
  skills/<skill>/SKILL.md           one folder per skill, with its references/ when it has some
  agents/<agent>.md                 subagents
```

Bump `version` in `plugin.json` with every release, or users stay on the version they have.

## License

[MIT](LICENSE)
