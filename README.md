<p align="center">
  <img src="https://raw.githubusercontent.com/arcanic-kit/arcanic-claude-plugins/main/plugins/arcanic/.claude-plugin/icon.png" alt="Arcanic Kit logo" width="140" />
</p>

<h1 align="center">Arcanic Kit plugins for Claude Code</h1>

<p align="center">
  ✨ Teach <a href="https://code.claude.com">Claude Code</a> how <a href="https://github.com/arcanic-kit">Arcanic Kit</a> apps are built —<br />
  features written the kit's way, in your project's architecture.
</p>

<p align="center">
  <a href="https://github.com/arcanic-kit/arcanic-claude-plugins/actions/workflows/validate.yml"><img src="https://img.shields.io/github/actions/workflow/status/arcanic-kit/arcanic-claude-plugins/validate.yml?style=for-the-badge&logo=githubactions&logoColor=white&label=Validate" alt="Validate" /></a>
  <a href="https://code.claude.com"><img src="https://img.shields.io/badge/Claude%20Code-plugin-D97757?style=for-the-badge&logo=claude&logoColor=white" alt="Claude Code plugin" /></a>
  <a href="https://dotnet.microsoft.com"><img src="https://img.shields.io/badge/.NET-10%20%7C%2011-512BD4?style=for-the-badge&logo=dotnet&logoColor=white" alt=".NET 10 and 11" /></a>
  <a href="https://github.com/arcanic-kit/arcanic-claude-plugins/blob/main/LICENSE"><img src="https://img.shields.io/github/license/arcanic-kit/arcanic-claude-plugins?style=for-the-badge&color=B026B5" alt="MIT license" /></a>
</p>

<p align="center">
  📖 Documentation: <a href="https://arcanic-kit.com/docs/claude-code">arcanic-kit.com/docs/claude-code</a>
</p>

## 🌟 Features

- 🧩 **The kit's flow, every time**: an endpoint receives the request, a validator checks it, a command handler changes the aggregate through a repository and saves once, and the `Result` becomes the right HTTP response
- 🏛️ **Your architecture**: recognizes a vertical slice, clean architecture or modular monolith solution, and copies the closest existing example
- 🚀 **New projects in one request**: starts a Web API from one of the [templates](https://github.com/arcanic-kit/Templates), renamed to your project, building and passing its tests
- 🔁 **Migrations**: moves a codebase from MediatR or FluentValidation to Arcanic Kit, step by step, building after each one
- 📦 **One plugin per library**: install `arcanic` for the whole kit, or only the plugin of the library you use; each reference loads only when your code uses it
- 🕵️ **A reviewer agent**: checks your changes against the kit's conventions and reports each problem with its file and line
- 🧭 **Your conventions first**: a project's own `AGENTS.md` or `CLAUDE.md` wins over the plugin's defaults

## 📦 Installation

Add the marketplace, then install **`arcanic`**, which brings the five library plugins with it. In Claude Code:

```
/plugin marketplace add arcanic-kit/arcanic-claude-plugins
/plugin install arcanic@arcanic-kit
```

Or from a terminal:

```bash
claude plugin marketplace add arcanic-kit/arcanic-claude-plugins
claude plugin install arcanic@arcanic-kit
```

Using only one library? Install its plugin alone, for example `/plugin install arcanic-result@arcanic-kit`.

Update later with `claude plugin update arcanic@arcanic-kit`, or turn on auto-update for the marketplace in `/plugin`, under **Marketplaces**.

### 👥 For a team

To have Claude Code offer the plugins to everyone who opens your repository, commit this in `.claude/settings.json`. Projects started from a [template](https://github.com/arcanic-kit/Templates) already have it.

```json
{
  "extraKnownMarketplaces": {
    "arcanic-kit": {
      "source": { "source": "github", "repo": "arcanic-kit/arcanic-claude-plugins" }
    }
  },
  "enabledPlugins": {
    "arcanic@arcanic-kit": true,
    "arcanic-mediator@arcanic-kit": true,
    "arcanic-result@arcanic-kit": true,
    "arcanic-fluentvalidation@arcanic-kit": true,
    "arcanic-endpoints@arcanic-kit": true,
    "arcanic-repository@arcanic-kit": true
  }
}
```

Keep only the library plugins your project uses, or only `arcanic` and the libraries it needs: `arcanic` depends on all five.

## 🧰 The plugins

| Plugin | Skills | Use it to |
|---|---|---|
| ✨ **`arcanic`** | `/arcanic:add-feature`, `/arcanic:new-project`, the `arcanic-reviewer` agent | Add a use case in your project's architecture, start a Web API from a [template](https://github.com/arcanic-kit/Templates), and review changes against the kit's conventions. Installs the five plugins below |
| 🧭 **`arcanic-mediator`** | `arcanic-mediator:mediator`, `/arcanic-mediator:migrate-from-mediatr` | Write commands, queries, events and pipeline behaviors, and move a codebase from MediatR |
| ✅ **`arcanic-result`** | `arcanic-result:result` | Return `Result` and typed errors instead of throwing for expected failures |
| 🛡️ **`arcanic-fluentvalidation`** | `arcanic-fluentvalidation:validation`, `/arcanic-fluentvalidation:migrate-from-fluentvalidation` | Write and test validators, and move a codebase from FluentValidation |
| 🔌 **`arcanic-endpoints`** | `arcanic-endpoints:endpoints` | Declare REPR endpoints, groups, binding and responses on Minimal APIs |
| 🗄️ **`arcanic-repository`** | `arcanic-repository:repository` | Persist aggregates through repositories and the unit of work, on EF Core or Dapper |

You don't have to type the skills: Claude loads one when a request matches, such as "add an endpoint to cancel an order" or "replace MediatR". Type a skill's name to choose it yourself.

> 🕵️ The **`arcanic-reviewer`** agent reviews your changes against the kit's conventions: a `Result` for expected failures, one save per command, events published after the save, endpoints without logic, and layer and module boundaries. Ask Claude to "review my changes with the arcanic-reviewer agent".

## 🛠️ Development

Try the plugins without installing them. `arcanic` needs its dependencies loaded next to it:

```bash
claude --plugin-dir ./plugins/arcanic --plugin-dir ./plugins/arcanic-mediator --plugin-dir ./plugins/arcanic-result \
       --plugin-dir ./plugins/arcanic-fluentvalidation --plugin-dir ./plugins/arcanic-endpoints --plugin-dir ./plugins/arcanic-repository
```

Edit a skill, then run `/reload-plugins` in the session. Validate before opening a pull request (CI runs the same commands):

```bash
claude plugin validate . --strict
for plugin in plugins/*/; do claude plugin validate "$plugin" --strict; done
```

Bump `version` in a plugin's `plugin.json` with every release of it, or users keep the version they have.

## 📂 Repository layout

```
.claude-plugin/marketplace.json     the marketplace: lists the six plugins
plugins/<plugin>/
  .claude-plugin/plugin.json        the plugin's manifest (name, version, description, dependencies) and its icon
  skills/<skill>/SKILL.md           one folder per skill, with its references/ when it has some
  agents/<agent>.md                 subagents (arcanic only)
CLAUDE.md                           where each skill's content comes from, and how to keep it current
```

## 🤝 Contributing

See [CLAUDE.md](CLAUDE.md) for where each skill's content comes from and how to write one, and the organization's [contributing guide](https://github.com/arcanic-kit/.github/blob/main/CONTRIBUTING.md).

## 💬 Support

- 🐛 [Report an issue](https://github.com/arcanic-kit/arcanic-claude-plugins/issues)
- 📖 [Library documentation](https://arcanic-kit.com)

## 📄 License

MIT — see [LICENSE](https://github.com/arcanic-kit/arcanic-claude-plugins/blob/main/LICENSE).
