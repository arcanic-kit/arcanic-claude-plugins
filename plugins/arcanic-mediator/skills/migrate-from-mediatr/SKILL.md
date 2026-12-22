---
name: migrate-from-mediatr
description: Migrate a .NET codebase from MediatR to Arcanic.Mediator. Splits requests into commands and queries, renames handlers and calls, ports behaviors and pre/post processors, swaps the registration, and builds and tests after each step.
when_to_use: The user wants to replace MediatR with Arcanic.Mediator, asks what changes when moving off MediatR (including because of MediatR's commercial license from version 13), or a project references the MediatR package and the user asks to adopt Arcanic Kit.
argument-hint: [project or folder to migrate]
---

# Migrate from MediatR to Arcanic.Mediator

Most of a migration is renaming. The real decisions are: **is each request a command or a query**, and where do behaviors and processors go. Docs: https://arcanic-kit.com/docs/coming-from-mediatr

## 1. Survey first

- Find every MediatR reference: `PackageReference`/`PackageVersion` entries for `MediatR` and `MediatR.Contracts`, `using MediatR;`, `IRequest`, `INotification`, `IRequestHandler`, `INotificationHandler`, `IPipelineBehavior`, `IRequestPreProcessor`, `IRequestPostProcessor`, `IStreamRequest`, `IRequestExceptionHandler`, `INotificationPublisher`, `AddMediatR`, `.Send(`, `.Publish(`.
- Check the git working tree is clean, so the user can review the migration as one diff.
- Report the counts and anything with **no direct equivalent** (below) before changing code, and agree on how to handle it.

## 2. Mapping

| MediatR | Arcanic.Mediator |
|---|---|
| `IRequest<TResponse>` | `ICommand<TResult>` if it changes state, `IQuery<TResult>` if it only reads |
| `IRequest` | `ICommand` |
| `IRequestHandler<TRequest, TResponse>` | `ICommandHandler<TCommand, TResult>` or `IQueryHandler<TQuery, TResult>` |
| `IRequestHandler<TRequest>` | `ICommandHandler<TCommand>` |
| `INotification` | `IEvent` |
| `INotificationHandler<T>` | `IEventHandler<T>` |
| `Handle(request, cancellationToken)` | `HandleAsync(message, CancellationToken cancellationToken = default)` |
| `ISender.Send` / `IMediator.Send` | `IMediator.SendAsync` |
| `IPublisher.Publish` / `IMediator.Publish` | `IPublisher.PublishAsync`: **`IMediator` doesn't publish** |
| `IPipelineBehavior<TRequest, TResponse>` with `where TRequest : notnull` | `IPipelineBehavior<TMessage, TResponse>` with `where TMessage : IMessage` |
| `RequestHandlerDelegate<TResponse>`, `await next()` | `PipelineDelegate<TResponse>`, `await next(cancellationToken)` |
| `IRequestPreProcessor<T>` | `ICommandPreHandler<T>` / `IQueryPreHandler<T>` / `IEventPreHandler<T>` |
| `IRequestPostProcessor<T, TResponse>` | `ICommandPostHandler<T>`... **without the response**; one that reads the response becomes a behavior |
| `MediatR.Unit` | `Arcanic.Mediator.Abstractions.Unit` |
| `services.AddMediatR(cfg => ...)` | `services.AddArcanicMediator().AddCommands(asm).AddQueries(asm).AddEvents(asm)` |
| `cfg.AddOpenBehavior(typeof(X<,>))` | `.AddPipelineBehavior(typeof(X<,>))` (or the command/query/event-scoped variants) |

Namespaces: `Arcanic.Mediator.Command.Abstractions` (+ `.Handler`), `Arcanic.Mediator.Query.Abstractions` (+ `.Handler`), `Arcanic.Mediator.Event.Abstractions` (+ `.Handler`; `IPublisher` is here), `Arcanic.Mediator.Request.Abstractions` (`IMediator`), `Arcanic.Mediator.Abstractions` and `.Abstractions.Pipeline` (`IMessage`, `PipelineDelegate`). Registration: `using Arcanic.Mediator; using Arcanic.Mediator.Command; using Arcanic.Mediator.Query; using Arcanic.Mediator.Event;`.

Deciding command or query: a handler that writes (adds, updates, deletes, sends, publishes) is a command. One that only reads is a query. If a "query" also writes, make it a command and mention it to the user.

## 3. No direct equivalent

| MediatR | What to do |
|---|---|
| `IStreamRequest` / `IStreamRequestHandler` | A query can return `IAsyncEnumerable<T>`, but behaviors wrap only creating it, not enumerating it. Flag each one. |
| `IRequestExceptionHandler` / `IRequestExceptionAction` | A pipeline behavior with try/catch around `next`. For expected failures, suggest returning a `Result` (Arcanic.Result) instead. |
| `INotificationPublisher` / `TaskWhenAllPublisher` | Events always run **sequentially, in registration order**. Flag code that relied on parallel handlers. |
| `ISender.Send(object)` | No `object` overload: send the typed message. |

## 4. Steps (build after each)

1. **Packages**: replace `MediatR` with `Arcanic.Mediator.Command`, `.Query` and `.Event` (only the kinds used), and `MediatR.Contracts` with the matching `*.Abstractions` packages in projects that only declare messages. Add `Arcanic.Mediator.OpenTelemetry` if the app uses OpenTelemetry. Respect central package management (`Directory.Packages.props`) and target .NET 10 or 11 (11.x packages; 10.1.0 for .NET 8 and 9).
2. **Messages**: `IRequest<T>` becomes `ICommand<T>` / `IQuery<T>`, and `INotification` becomes `IEvent`.
3. **Handlers**: change the interfaces, rename `Handle` to `HandleAsync`, and give the token a default (`CancellationToken cancellationToken = default`).
4. **Callers**: `Send` becomes `SendAsync`. `mediator.Publish` becomes `publisher.PublishAsync`, injecting `IPublisher` where needed.
5. **Behaviors and processors**: port them as in the table. Pick the narrowest behavior scope that fits (`ICommandPipelineBehavior` for a transaction or validation behavior).
6. **Registration**: replace `AddMediatR` with `AddArcanicMediator(...)`. If handlers use a `DbContext` or other scoped services, set `MediatorLifetime` and `HandlerLifetime` to `InstanceLifetime.Scoped` (the default is Transient).
7. **Tests**: update mocks (`SendAsync`, `PublishAsync` on `IPublisher`) and run `dotnet test`. A message without a registered handler throws when sent, so exercise every endpoint or controller test.
8. Search again for `MediatR`: nothing may remain.

## 5. Related

- A MediatR validation behavior built on FluentValidation: migrate the validators with `arcanic-fluentvalidation:migrate-from-fluentvalidation`. With Arcanic.Endpoints, `AddValidation()` can replace the behavior entirely.
- To go further, handlers can return `Result` (`arcanic-result:result`) instead of throwing for expected failures. Suggest it, don't do it unasked.
