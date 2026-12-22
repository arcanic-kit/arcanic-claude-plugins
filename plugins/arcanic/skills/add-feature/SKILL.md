---
name: add-feature
description: Add a use case to a .NET app built with Arcanic Kit, from its endpoint to its data access, in the app's own architecture (vertical slice, clean architecture or modular monolith). Covers commands, queries, endpoints, validators, domain rules, aggregates, events, cross-module queries and their tests.
when_to_use: The user asks to add, implement or scaffold an endpoint, feature, use case, command, query, aggregate, entity, domain event or event handler in a project that references Arcanic.* NuGet packages (Arcanic.Mediator, Arcanic.Endpoints, Arcanic.Result, Arcanic.Repository, Arcanic.FluentValidation).
argument-hint: <what the feature does, e.g. "cancel an order">
---

# Add a feature to an Arcanic Kit app

A feature in Arcanic Kit always flows the same way, whatever the architecture:

```
HTTP request ─> endpoint (Arcanic.Endpoints) ─> validator (Arcanic.FluentValidation, runs before the endpoint)
             ─> IMediator.SendAsync ─> command or query handler (Arcanic.Mediator)
             ─> aggregate methods returning Result + repositories from IUnitOfWork (Arcanic.Repository)
             ─> Result / Result<T> (Arcanic.Result) ─> HTTP status from the error's type
```

The architecture only decides **where each piece lives**.

## Steps

1. **Check it's an Arcanic Kit app.** Look for `Arcanic.` in `Directory.Packages.props` or the `.csproj` files. If none is there, say so and offer `/arcanic:new-project` instead of improvising.
2. **Read the project's own conventions first.** Look for `AGENTS.md`, `CLAUDE.md` and `README.md` in the solution folder. Projects started from the Arcanic templates have an `AGENTS.md` with step-by-step recipes. **The project's files win over this skill**, and the code wins over both.
3. **Identify the architecture** and read the matching reference:

   | What you see | Architecture | Reference |
   |---|---|---|
   | One project; `Features/<Area>/<Verb><Noun>.cs` files that hold the command, validator, handler and endpoint together | Vertical slice | [references/vertical-slice.md](references/vertical-slice.md) |
   | `*.Domain`, `*.Application`, `*.Infrastructure`, `*.WebApi` projects; `UseCases/<Aggregate>/<Action>/` folders | Clean architecture | [references/clean-architecture.md](references/clean-architecture.md) |
   | `src/Modules/<Module>/` with `<Module>` and `<Module>.Contracts` projects | Modular monolith | [references/modular-monolith.md](references/modular-monolith.md) |
   | Something else | Follow the closest existing pattern in the code. If there is none, ask which of the three to follow. |

4. **Find the closest existing example and copy its shape**: same kind of change (command or query), same binding (body, route, route plus body, query string), same return (nothing, an id, data). Match its usings, naming, comments and test style.
5. **Plan before writing.** Decide and tell the user in a few lines:
   - command (changes state) or query (reads only);
   - verb and route (plural nouns, `{id:guid}`, non-CRUD actions as sub-resources like `POST /v1/orders/{id}/cancel`);
   - the failures it can return, each an `Error` with its type: Validation 400, NotFound 404, Conflict 409, Unauthorized 401, Forbidden 403, Failure 500;
   - whether the domain needs a new method or error, a new repository query, an event, or a migration.
6. **Write the code** following the reference.
7. **Write the tests** the project's conventions call for: handler tests (one per outcome), validator tests with `TestValidate`, domain tests for a new rule.
8. **Add a migration** if the EF Core model changed (the command is in the project's `AGENTS.md` or README; `dotnet tool restore` first if `dotnet ef` is a local tool).
9. **Build and test**: `dotnet build`, then `dotnet test`. The templates treat warnings as errors, so fix every warning. Don't stop at code that doesn't compile.
10. **Add a request** to the project's `.http` file if it has one.
11. **Report**: the files created and changed, the route, and the status codes it can return.

## Rules that hold in every architecture

- **Every handler returns a `Result` or `Result<T>`.** Expected failures (not found, conflict, invalid state) are `Error`s returned, never exceptions thrown.
- **Errors are declared once**, in a static `<Aggregate>Errors` class next to the aggregate, with codes `<Aggregate>.<Reason>`: `Error.NotFound("Order.NotFound", $"Order {id} was not found.")`.
- **State changes go through aggregate methods that return `Result`.** A handler calls the method and returns its failure as is (`if (changed.IsFailure) return changed;`).
- **Handlers inject `IUnitOfWork`** and get each repository into a variable named after its interface: `var orderRepository = unitOfWork.GetRepository<IOrderRepository>();`. Never chain a call on `GetRepository<...>()`.
- **A command calls `unitOfWork.SaveChangesAsync` exactly once, at the end.** Repositories never save.
- **Events are published with `IPublisher.PublishAsync` after the save**, carry ids and values (never entities), and are named in the past tense. Each reaction is its own `IEventHandler<TEvent>`; a non-critical one (email, notification) catches and logs its own failures.
- **Validators check the request's shape** (required, lengths, ranges, formats). Business rules stay in the domain, even when a validator repeats one.
- **Endpoints contain no logic**: they send the command or query to `IMediator` and return the result (mapping it with `result.Map(...)` when the request and command are separate types).
- **`Configure` documents the endpoint**: verb and route, `.InGroup<TGroup>()`, `.Name(...)`, `.Summary(...)`, and `.ProducesProblem(...)` for each failure status other than 400 and 500.
- **Binding**: GET and DELETE read the route and query string; POST, PUT and PATCH read the JSON body unless a member says otherwise. A POST with only a route value needs `[FromRoute]`; a route value plus a body is `([FromRoute] Guid Id, [FromBody] XBody Body)`.
- **Time comes from an injected `TimeProvider`** in handlers and is passed to the domain as a parameter. Never `DateTime.UtcNow`.
- **Nothing is registered by hand**: handlers, endpoints, validators and repositories are found by assembly scanning.
- Primary constructors for injection, `sealed` types, file-scoped namespaces, `Async` suffix and a `CancellationToken` on every async method, package versions only in `Directory.Packages.props`.

## Things to avoid

- Returning entities from handlers or endpoints.
- Calling `SaveChangesAsync` from a repository or more than once in a handler (use `BeginTransactionAsync` / `CommitTransactionAsync` on the unit of work if several saves must commit together).
- Navigation properties between aggregates: they point at each other by id.
- Business rules in validators, endpoints or repositories.
- Adding a package version to a `.csproj` when the solution uses central package management.

For library details, see the `arcanic-mediator:mediator`, `arcanic-result:result`, `arcanic-endpoints:endpoints`, `arcanic-fluentvalidation:validation` and `arcanic-repository:repository` skills, or https://arcanic-kit.com/docs.
