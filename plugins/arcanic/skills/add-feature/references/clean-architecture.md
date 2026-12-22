# Clean architecture

Four projects, dependencies pointing inward. Source: the `clean-architecture` template (https://github.com/arcanic-kit/Templates/tree/main/templates/clean-architecture). Replace `App` below with the solution's prefix.

```
App.Domain          (no project references)   aggregates, entities, <Aggregate>Errors, repository interfaces
App.Application     -> Domain                 commands, queries, events, handlers, DTOs, pipeline behaviors, service interfaces
App.Infrastructure  -> Application            AppDbContext, configurations, repository implementations, migrations
App.WebApi          -> Application, Infrastructure   Program.cs, endpoint groups, endpoints with request, validator, response
```

Never add a `ProjectReference` that points outward. Domain has no EF Core, ASP.NET Core or mediator types. Application has no EF Core, `DbContext` or HTTP types. Endpoints never use Infrastructure types.

## Add a command

**Application**, `UseCases/<Aggregate>/<Action>/`:

```csharp
// <Action><Aggregate>Command.cs
using Arcanic.Mediator.Command.Abstractions;
using Arcanic.Result;

namespace App.Application.UseCases.Orders.Cancel;

public sealed record CancelOrderCommand(Guid Id) : ICommand<Result>;          // or ICommand<Result<Guid>> to return an id
```

```csharp
// <Action><Aggregate>CommandHandler.cs
using Arcanic.Mediator.Command.Abstractions.Handler;
using Arcanic.Repository.Abstractions;
using Arcanic.Result;
using App.Domain.Orders;

namespace App.Application.UseCases.Orders.Cancel;

public sealed class CancelOrderCommandHandler(IUnitOfWork unitOfWork, TimeProvider timeProvider) : ICommandHandler<CancelOrderCommand, Result>
{
    public async Task<Result> HandleAsync(CancelOrderCommand command, CancellationToken cancellationToken = default)
    {
        var orderRepository = unitOfWork.GetRepository<IOrderRepository>();
        var order = await orderRepository.GetWithLinesAsync(command.Id, cancellationToken);

        if (order is null)
        {
            return OrderErrors.NotFound(command.Id);
        }

        var cancelled = order.Cancel(timeProvider.GetUtcNow().UtcDateTime);

        if (cancelled.IsFailure)
        {
            return cancelled;
        }

        await unitOfWork.SaveChangesAsync(cancellationToken);

        return Result.Success();
    }
}
```

- A tracked entity loaded from the write side needs no `Update` call; a root whose **child collection** changed is staged with `orderRepository.Update(order)` so new children are inserted.
- A new rule is a method on the aggregate returning `Result`, and its error goes in `<Aggregate>Errors`.

## Add a query

**Application**, `UseCases/<Aggregate>/<Action>/`: `<Action><Aggregate>Query : IQuery<Result<XDto>>` and its handler, which reads **only through the read repository** and returns a DTO:

```csharp
public sealed class GetOrderByIdQueryHandler(IUnitOfWork unitOfWork) : IQueryHandler<GetOrderByIdQuery, Result<OrderDto>>
{
    public async Task<Result<OrderDto>> HandleAsync(GetOrderByIdQuery query, CancellationToken cancellationToken = default)
    {
        var orderReadRepository = unitOfWork.GetRepository<IOrderReadRepository>();
        var order = await orderReadRepository.GetWithLinesAsync(query.Id, cancellationToken);

        return order is null ? OrderErrors.NotFound(query.Id) : OrderDto.From(order);
    }
}
```

DTOs live in `UseCases/<Aggregate>/<Aggregate>Dto.cs` with a `static From(entity)`. A new read is declared on `I<Aggregate>ReadRepository` (Domain) and implemented in `Infrastructure/Persistence/Repositories/<Aggregate>/<Aggregate>ReadRepository.cs`, an `internal sealed` class extending `EfCoreReadRepository<AppDbContext, X, Guid>` that queries `Query` (untracked).

## Add an endpoint

**WebApi**, one folder per endpoint, `Endpoints/V1/<Aggregate>/<Action>/`:

```csharp
// CreateProductRequest.cs: read from the JSON body of POST /v1/products
public sealed record CreateProductRequest(string Name, string Sku, decimal Price);

// CreateProductResponse.cs (only when it returns data)
public sealed record CreateProductResponse(Guid Id);

// CreateProductRequestValidator.cs (only when there's input to check)
public sealed class CreateProductRequestValidator : AbstractValidator<CreateProductRequest>   // using Arcanic.FluentValidation;
{
    public CreateProductRequestValidator()
    {
        RuleFor(static request => request.Name).NotEmpty().MaximumLength(200);
        RuleFor(static request => request.Price).GreaterThan(0);
    }
}

// CreateProductEndpoint.cs: translates only, request to command and result to response
public sealed class CreateProductEndpoint(IMediator mediator) : IEndpoint<CreateProductRequest, Result<CreateProductResponse>>
{
    public static void Configure(IEndpointDefinition endpoint) =>
        endpoint.Post()
            .InGroup<ProductsGroup>()
            .Name("CreateProduct")
            .Summary("Create a product")
            .ProducesProblem(StatusCodes.Status409Conflict);

    public async Task<Result<CreateProductResponse>> HandleAsync(CreateProductRequest request, CancellationToken cancellationToken)
    {
        var result = await mediator.SendAsync(new CreateProductCommand(request.Name, request.Sku, request.Price), cancellationToken);

        return result.Map(static id => new CreateProductResponse(id));
    }
}
```

Endpoints inject only `IMediator` (plus `IEndpointContext` when they need the user). Groups are in `Endpoints/Groups.cs`: `ApiV1Group` (`/v1`) and one group per aggregate.

## Add an event and its handlers

- `Application/Events/<Aggregate>/<Event>/<Event>Event.cs`: a record implementing `IEvent` with ids and values.
- Published from the command handler with an injected `IPublisher`, after `SaveChangesAsync`.
- Each reaction in the same folder: `<Reaction>Handler.cs` implementing `IEventHandler<TEvent>`, with only its own dependencies. A non-critical reaction catches and logs its failures.

## Add an aggregate

1. **Domain** `Domain/<Aggregates>/`: the root (`AggregateRoot<Guid>`), its child entities (`Entity<Guid>`, `internal static Create`), `<Aggregate>Errors`, `I<Aggregate>Repository : IRepository<X, Guid>` (write side, tracked) and `I<Aggregate>ReadRepository : IReadRepository<X, Guid>` (read side, untracked). Declare only the aggregate's own queries: `GetByIdAsync`, `AddAsync`, `Update`, `Remove`, `ExistsAsync` and `CountAsync` are inherited.
2. **Infrastructure**: a `DbSet` in `AppDbContext`; `Persistence/Configurations/<Entity>Configuration.cs` (explicit snake_case names, `ValueGeneratedNever()` on ids, computed properties ignored, children with a shadow foreign key and `UsePropertyAccessMode(PropertyAccessMode.Field)`); `Persistence/Repositories/<Aggregates>/` with both repositories (`EfCoreRepository` using `Set`, `EfCoreReadRepository` using `Query`); then a migration (`--project src/App.Infrastructure --output-dir Persistence/Migrations`).
3. **Application**: `<Aggregate>Dto` and the use cases.
4. **WebApi**: a group in `Groups.cs` and the endpoints.

## Pipeline behaviors and external services

- Behaviors: `Application/Common/Behaviors/<Name>Behavior.cs`, registered in `ApplicationExtensions.cs` (`AddPipelineBehavior`, `AddCommandPipelineBehavior`, `AddQueryPipelineBehavior`...). They run in registration order.
- External service: the interface in `Application/Common/<Concern>/I<Service>.cs`, the `internal sealed` implementation in `Infrastructure/<Concern>/`, registered in `InfrastructureExtensions.cs`.

## Tests

One test project per layer, laid out like it (`tests/App.Application.UnitTests/UseCases/Orders/Cancel/CancelOrderCommandHandlerTests.cs`):
- **Domain**: each rule's success and failure.
- **Application**: one test per handler outcome; substitute repositories served from a substitute `IUnitOfWork`; assert `SaveChangesAsync` received once on success, never on failure; substitute `IPublisher` to assert events.
- **WebApi**: endpoints with a substitute handler behind a real mediator, checking the status, body and the exact command sent; validators with `TestValidate`.
