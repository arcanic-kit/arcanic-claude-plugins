---
name: new-project
description: Start a new .NET Web API from an Arcanic Kit template (clean architecture, vertical slice or modular monolith), renamed to the user's project name, building and passing its tests.
when_to_use: The user wants to create, start, bootstrap or scaffold a new .NET API, service or solution with Arcanic Kit, or asks which Arcanic architecture or template to pick.
argument-hint: [project name] [clean-architecture | vertical-slice | modular-monolith]
---

# Start a project from an Arcanic Kit template

The templates at https://github.com/arcanic-kit/Templates are complete, runnable .NET solutions (the same online shop API in three architectures) that use every Arcanic Kit library. They are reference solutions you copy and rename, **not** `dotnet new` templates.

## 1. Pick the template

If the user didn't name one, recommend one from what they said, in one or two sentences, and confirm:

| Template | Organized by | Pick it when |
|---|---|---|
| `clean-architecture` | Technical layer: Domain, Application, Infrastructure, WebApi projects | Rich business rules that must stay independent of the database and the web framework |
| `vertical-slice` | Feature: one file per use case, from endpoint to data access, in one project | A small or medium API where features change independently; least ceremony |
| `modular-monolith` | Business module, then feature; modules talk only through contracts | A larger system, several teams, or modules that may become services later |

The catalog `templates.json` at the root of the Templates repository is the source of truth: read it after cloning, and only use templates whose `status` is `stable` or `preview`.

## 2. Get the template

Clone to a temporary folder outside the user's project, then copy **only the chosen template folder** to the destination the user wants (default: a new folder named after the project in the current directory). Don't overwrite an existing non-empty folder without asking.

```bash
git clone --depth 1 https://github.com/arcanic-kit/Templates.git <temp>/arcanic-templates
cp -r <temp>/arcanic-templates/templates/<template> <destination>
```

Each template is self-contained (its own `global.json`, `Directory.Build.props`, `Directory.Packages.props`, `.editorconfig`, `.vscode/`, `.claude/settings.json` and `dotnet-tools.json`), so nothing else from the repository is needed. Keep `.claude/settings.json`: it offers this plugin to everyone who opens the new project in Claude Code. Delete any `bin/`, `obj/` and `TestResults/` folders that came along, then delete the temporary clone.

## 3. Rename

Each template uses one PascalCase prefix: `CleanArchitecture`, `VerticalSlice` or `ModularMonolith`. Replace it with the project name (PascalCase, a valid C# identifier, such as `Acme.Billing` or `Billing`) **in folder names, file names and file contents**, including the `.slnx`, `.csproj`, `.http`, `AppHost.cs`, `aspire.config.json`, migrations and `.vscode/*.json`.

- Rename files and folders deepest first, so parent paths stay valid while you go.
- Replace in text files only (`*.cs`, `*.csproj`, `*.slnx`, `*.props`, `*.json`, `*.http`, `*.md`, `*.yml`).
- Afterwards, search for the old prefix again: there must be no match left outside `README.md` prose you chose to keep.
- Leave the sample domain (products and orders) unless the user asks to remove it. It's the set of examples the conventions file points to. If they want it gone, remove it only after their first feature exists, so they keep something to copy.

## 4. Check it works

Check that the .NET SDK named in `global.json` is installed (`dotnet --list-sdks`). If it isn't, tell the user which one to install instead of editing `global.json`. Then:

```bash
cd <destination>
dotnet build
dotnet test
```

Warnings are errors. Fix anything the rename broke. Optionally `git init` and make a first commit if the user wants it.

## 5. Hand over

Tell the user:
- how to run it: `dotnet run --project aspire/<Name>.AppHost` (Aspire dashboard with traces) or `dotnet run --project src/<Name>.WebApi` (Scalar UI at `/scalar`);
- that `AGENTS.md` in the new folder holds the project's conventions and recipes, which Claude and other agents read;
- that `/arcanic:add-feature` adds the next use case the same way.
