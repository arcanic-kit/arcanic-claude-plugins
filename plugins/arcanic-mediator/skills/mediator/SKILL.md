---
name: mediator
description: Arcanic.Mediator reference for writing, registering and testing commands, queries, events, pipeline behaviors and pre/post handlers in .NET, with OpenTelemetry tracing.
when_to_use: Code uses or should use Arcanic.Mediator (ICommand, IQuery, IEvent, ICommandHandler, IQueryHandler, IEventHandler, IMediator.SendAsync, IPublisher.PublishAsync, IPipelineBehavior, AddArcanicMediator), or the user asks how to dispatch messages, add a pipeline behavior, or trace handlers. For a whole new use case, prefer arcanic:add-feature from the arcanic plugin when it is installed.
---

# Arcanic.Mediator

A mediator for CQRS: commands change state, queries read, events notify any number of handlers. Docs: https://arcanic-kit.com/docs/mediator/getting-started

## Packages

| Package | For |
|---|---|
| `Arcanic.Mediator.Command` / `.Query` / `.Event` | Each message kind, with its registration. Install only the kinds you use. |
| `Arcanic.Mediator.OpenTelemetry` | `AddTelemetry()`: a span and a duration metric per dispatch |
| `Arcanic.Mediator.*.Abstractions` | Interfaces only, for domain and application projects that must not reference implementations |

Versions follow .NET: 11.x supports .NET 10 and 11 (10.1.0 for .NET 8 and 9). With central package management, versions go in `Directory.Packages.props`.

## Messages and handlers

```csharp
using Arcanic.Mediator.Command.Abstractions;           // ICommand, ICommand<T>
using Arcanic.Mediator.Command.Abstractions.Handler;   // ICommandHandler<,>
using Arcanic.Mediator.Query.Abstractions;             // IQuery<T>
using Arcanic.Mediator.Query.Abstractions.Handler;     // IQueryHandler<,>
using Arcanic.Mediator.Event.Abstractions;             // IEvent, IPublisher
using Arcanic.Mediator.Event.Abstractions.Handler;     // IEventHandler<>
using Arcanic.Mediator.Request.Abstractions;           // IMediator
using Arcanic.Mediator.Abstractions;                   // IMessage, Unit

public sealed record CancelOrderCommand(Guid Id) : ICommand<Result>;
public sealed class CancelOrderHandler(IUnitOfWork unitOfWork) : ICommandHandler<CancelOrderCommand, Result>
{
    public async Task<Result> HandleAsync(CancelOrderCommand command, CancellationToken cancellationToken = default) { /* ... */ }
}

public sealed record GetOrderQuery(Guid Id) : IQuery<Result<OrderDto>>;
public sealed class GetOrderHandler(/* ... */) : IQueryHandler<GetOrderQuery, Result<OrderDto>> { /* HandleAsync */ }

public sealed record OrderPlacedEvent(Guid OrderId, decimal Total) : IEvent;
public sealed class LogOrderPlacedHandler(ILogger<LogOrderPlacedHandler> logger) : IEventHandler<OrderPlacedEvent>
{
    public Task HandleAsync(OrderPlacedEvent @event, CancellationToken cancellationToken = default) { /* ... */ }
}
```

- `ICommand` with `ICommandHandler<TCommand>` for a command that returns nothing. In Arcanic Kit apps, prefer `ICommand<Result>` so failures are values.
- One handler per command or query; sending one without a registered handler throws.
- Every handler of an event runs, **one after another, in registration order** (no parallel publishing). An exception skips the handlers after it. Publishing an event with no handlers does nothing.
- Handlers can be `internal`: registration scans them.

## Sending and publishing

`IMediator` sends commands and queries; **events go through `IPublisher`**:

```csharp
var result = await mediator.SendAsync(new GetOrderQuery(id), cancellationToken);
await publisher.PublishAsync(new OrderPlacedEvent(order.Id, order.Total), cancellationToken);
```

In Arcanic Kit apps, publish **after** `unitOfWork.SaveChangesAsync`, so no handler reacts to a change that wasn't stored.

## Registration

```csharp
using Arcanic.Mediator;
using Arcanic.Mediator.Abstractions.Configuration;   // InstanceLifetime
using Arcanic.Mediator.Command;
using Arcanic.Mediator.Query;
using Arcanic.Mediator.Event;

builder.Services.AddArcanicMediator(configuration =>
    {
        // Scoped when handlers use scoped services such as a DbContext or IUnitOfWork. Default: Transient.
        configuration.MediatorLifetime = InstanceLifetime.Scoped;
        configuration.HandlerLifetime = InstanceLifetime.Scoped;
    })
    .AddPipelineBehavior(typeof(LoggingBehavior<,>))
    .AddCommands(assembly)
    .AddQueries(assembly)
    .AddEvents(assembly)
    .AddTelemetry();
```

A singleton mediator with scoped handlers is rejected at startup.

## Pipeline behaviors

| Interface | Runs for | Register with |
|---|---|---|
| `IPipelineBehavior<TMessage, TResponse>` | every message | `AddPipelineBehavior` |
| `IRequestPipelineBehavior<,>` | commands and queries | `AddRequestPipelineBehavior` |
| `ICommandPipelineBehavior<,>` | commands | `AddCommandPipelineBehavior` |
| `IQueryPipelineBehavior<,>` | queries | `AddQueryPipelineBehavior` |
| `IEventPipelineBehavior<,>` | events | `AddEventPipelineBehavior` |

```csharp
using Arcanic.Mediator.Abstractions;
using Arcanic.Mediator.Abstractions.Pipeline;

public sealed class LoggingBehavior<TMessage, TResponse>(ILogger<LoggingBehavior<TMessage, TResponse>> logger)
    : IPipelineBehavior<TMessage, TResponse>
    where TMessage : IMessage
{
    public async Task<TResponse> HandleAsync(TMessage message, PipelineDelegate<TResponse> next, CancellationToken cancellationToken = default)
    {
        var response = await next(cancellationToken);

        if (response is Result { IsFailure: true } failure)
        {
            logger.LogWarning("{Message} failed: {Errors}", typeof(TMessage).Name, string.Join("; ", failure.Errors.Select(static e => e.Code)));
        }

        return response;
    }
}
```

Order: behaviors run in registration order, broadest scope first: generic, then request, then command/query/event behaviors, then pre-handlers, the handler, and post-handlers. Messages without a response (commands without a result, events) use `Unit` as `TResponse`.

## Pre and post handlers

`ICommandPreHandler<T>`, `ICommandPostHandler<T>`, `IQueryPreHandler<T>`, `IQueryPostHandler<T>`, `IEventPreHandler<T>`, `IEventPostHandler<T>`, each with `Task HandleAsync(T message, CancellationToken)`. They're found by the same scan. Post-handlers get the message, **not the response**: to inspect the response, write a behavior.

## Testing

`SendAsync` and `PublishAsync` are plain interface members: substitute them.

```csharp
var publisher = Substitute.For<IPublisher>();
// ... run the handler ...
await publisher.Received(1).PublishAsync(Arg.Is<OrderPlacedEvent>(e => e.OrderId == order.Id), Arg.Any<CancellationToken>());
```

Test handlers directly by constructing them. Test endpoints with a substitute `IMediator`, or with a substitute handler behind a real mediator.

## OpenTelemetry

`AddTelemetry()` emits spans `Send {Message}`, `Publish {Event}`, `Behavior {Behavior}`, `PreHandle`/`PostHandle`/`Handle {Handler}`, and the histogram `arcanic.mediator.dispatch.duration`. The app's own OpenTelemetry setup chooses the exporter. Without the package: `AddSource("Arcanic.Mediator")` and `AddMeter("Arcanic.Mediator")`. `AddTelemetry(o => o.RecordExceptionMessages = false)` keeps user input out of telemetry.

Coming from MediatR? Use `arcanic-mediator:migrate-from-mediatr`.
