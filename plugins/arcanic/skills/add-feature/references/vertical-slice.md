# Vertical slice

One Web API project organized by feature. Source: the `vertical-slice` template (https://github.com/arcanic-kit/Templates/tree/main/templates/vertical-slice). Replace `App` below with the project's root namespace.

```
src/App.WebApi/
  Features/<Area>/<Verb><Noun>.cs     one use case per file, from its endpoint to its data access
  Features/<Area>/<Area>Group.cs      the area's endpoint group (/v1/<area>)
  Domain/<Aggregate>/                 aggregates, <Aggregate>Errors, domain events, I<Aggregate>Repository
  Infrastructure/                     AppDbContext, configurations, repositories, migrations, external services
  Common/                             ApiV1Group, pipeline behaviors, external service interfaces
tests/App.UnitTests/                  Domain/<Aggregate>/, Features/<Area>/<Slice>HandlerTests.cs, <Slice>ValidatorTests.cs
```

**Slices never reference each other.** A slice may use `Domain/`, `Common/` and `AppDbContext`. Something two slices need is either duplicated (a small record) or moved to `Domain/` or `Common/`.

## Command slice

One file, `Features/<Area>/<Verb><Noun>.cs`, in this order: command (also the HTTP request), companion records, response, validator, handler (`internal`), endpoint.

```csharp
using Arcanic.Endpoints;
using Arcanic.FluentValidation;
using Arcanic.Mediator.Command.Abstractions;
using Arcanic.Mediator.Command.Abstractions.Handler;
using Arcanic.Mediator.Request.Abstractions;
using Arcanic.Repository.Abstractions;
using Arcanic.Result;
using Microsoft.AspNetCore.Mvc;
using App.WebApi.Domain.Products;

namespace App.WebApi.Features.Products;

/// <summary>A route value and a body: <c>PUT /v1/products/{id}/price</c> with <c>{ "price": 59.90 }</c>.</summary>
public sealed record ChangeProductPriceCommand([FromRoute] Guid Id, [FromBody] ChangeProductPriceBody Body) : ICommand<Result>;

public sealed record ChangeProductPriceBody(decimal Price);

public sealed class ChangeProductPriceValidator : AbstractValidator<ChangeProductPriceCommand>
{
    public ChangeProductPriceValidator()
    {
        RuleFor(static command => command.Body.Price).GreaterThan(0);
    }
}

internal sealed class ChangeProductPriceHandler(IUnitOfWork unitOfWork) : ICommandHandler<ChangeProductPriceCommand, Result>
{
    public async Task<Result> HandleAsync(ChangeProductPriceCommand command, CancellationToken cancellationToken = default)
    {
        var productRepository = unitOfWork.GetRepository<IProductRepository>();
        var product = await productRepository.GetByIdAsync(command.Id, cancellationToken);

        if (product is null)
        {
            return ProductErrors.NotFound(command.Id);
        }

        var changed = product.ChangePrice(command.Body.Price);

        if (changed.IsFailure)
        {
            return changed;
        }

        await unitOfWork.SaveChangesAsync(cancellationToken);

        return Result.Success();
    }
}

public sealed class ChangeProductPriceEndpoint(IMediator mediator) : IEndpoint<ChangeProductPriceCommand, Result>
{
    public static void Configure(IEndpointDefinition endpoint) =>
        endpoint.Put("{id:guid}/price")
            .InGroup<ProductsGroup>()
            .Name("ChangeProductPrice")
            .Summary("Change a product's price")
            .ProducesProblem(StatusCodes.Status404NotFound);

    public Task<Result> HandleAsync(ChangeProductPriceCommand command, CancellationToken cancellationToken) =>
        mediator.SendAsync(command, cancellationToken);
}
```

Variations:
- **Creates something, returns its id**: `ICommand<Result<CreateProductResponse>>` with `public sealed record CreateProductResponse(Guid Id);`; the handler builds the aggregate with its factory (`Product.Create(...)` returns `Result<Product>`), calls `productRepository.AddAsync(product.Value, ...)`, saves, and returns `new CreateProductResponse(product.Value.Id)`.
- **POST action with only a route value** (`POST /v1/orders/{id}/cancel`): `public sealed record CancelOrderCommand([FromRoute] Guid Id) : ICommand<Result>;`, route `"{id:guid}/cancel"`.
- **Publishes an event**: inject `IPublisher publisher`, and after `SaveChangesAsync` call `await publisher.PublishAsync(new OrderPlacedEvent(order.Id, ...), cancellationToken);`.
- A handler that needs a new lookup declares it on `I<Aggregate>Repository` and implements it in `Infrastructure/Persistence/Repositories/<Aggregate>Repository.cs` against `Set`.
- **Never** inject `AppDbContext` in a command handler: commands change data through the aggregates.

## Query slice

The query handler reads `AppDbContext` directly, never a repository or the unit of work, and never saves. Project straight into the response with `Select` when its values are stored columns. When the domain computes them, load with `AsNoTracking()` and map in memory.

```csharp
using Arcanic.Endpoints;
using Arcanic.Mediator.Query.Abstractions;
using Arcanic.Mediator.Query.Abstractions.Handler;
using Arcanic.Mediator.Request.Abstractions;
using Arcanic.Result;
using Microsoft.EntityFrameworkCore;
using App.WebApi.Domain.Products;
using App.WebApi.Infrastructure.Persistence;

namespace App.WebApi.Features.Products;

/// <summary>Read from the route: <c>GET /v1/products/{id}</c>.</summary>
public sealed record GetProductQuery(Guid Id) : IQuery<Result<GetProductResponse>>;

public sealed record GetProductResponse(Guid Id, string Name, string Sku, decimal Price, bool IsActive);

internal sealed class GetProductHandler(AppDbContext dbContext) : IQueryHandler<GetProductQuery, Result<GetProductResponse>>
{
    public async Task<Result<GetProductResponse>> HandleAsync(GetProductQuery query, CancellationToken cancellationToken = default)
    {
        var product = await dbContext.Products
            .Where(product => product.Id == query.Id)
            .Select(static product => new GetProductResponse(product.Id, product.Name, product.Sku, product.Price, product.IsActive))
            .FirstOrDefaultAsync(cancellationToken);

        return product is null ? ProductErrors.NotFound(query.Id) : product;
    }
}

public sealed class GetProductEndpoint(IMediator mediator) : IEndpoint<GetProductQuery, Result<GetProductResponse>>
{
    public static void Configure(IEndpointDefinition endpoint) =>
        endpoint.Get("{id:guid}")
            .InGroup<ProductsGroup>()
            .Name("GetProduct")
            .Summary("Get a product")
            .ProducesProblem(StatusCodes.Status404NotFound);

    public Task<Result<GetProductResponse>> HandleAsync(GetProductQuery query, CancellationToken cancellationToken) =>
        mediator.SendAsync(query, cancellationToken);
}
```

A list: `IQuery<Result<IReadOnlyList<XResponse>>>`, optional `Skip`/`Take` members read from the query string with a validator (`Take` between 1 and 100), and `return Result.Success<IReadOnlyList<XResponse>>(page);` (the implicit conversion doesn't work for interface types).

## Event and its reactions

- The event lives next to its aggregate, `Domain/<Aggregate>/<Event>Event.cs`: `public sealed record OrderPlacedEvent(Guid OrderId, string CustomerEmail, decimal Total) : IEvent;` (`using Arcanic.Mediator.Event.Abstractions;`).
- Each reaction is a slice without an endpoint, `Features/<Area>/<Reaction>.cs`:

```csharp
internal sealed class SendOrderConfirmationHandler(IEmailSender emailSender, ILogger<SendOrderConfirmationHandler> logger)
    : IEventHandler<OrderPlacedEvent>   // using Arcanic.Mediator.Event.Abstractions.Handler;
{
    public async Task HandleAsync(OrderPlacedEvent @event, CancellationToken cancellationToken = default)
    {
        try
        {
            await emailSender.SendAsync(/* ... */, cancellationToken);
        }
        catch (Exception exception) when (exception is not OperationCanceledException)
        {
            // Not critical: the order is saved already, so a failed email is logged rather than failing the request.
            logger.LogError(exception, "The confirmation email of order {OrderId} could not be sent", @event.OrderId);
        }
    }
}
```

## New feature area (a new aggregate)

1. `Domain/<Aggregates>/`: the root (`sealed class X : AggregateRoot<Guid>`, `private set` properties, a private parameterless constructor for EF Core, a private constructor plus a `static Result<X> Create(...)` factory, state changes as methods returning `Result`), `<Aggregate>Errors.cs`, and `I<Aggregate>Repository : IRepository<X, Guid>` (only the queries commands need). Child entities extend `Entity<Guid>` with an `internal static Create`.
2. `Infrastructure/Persistence/`: a `DbSet<X>` in `AppDbContext`; `Configurations/<Entity>Configuration.cs` with explicit snake_case table and column names and `ValueGeneratedNever()` on the id; `Repositories/<Aggregate>Repository.cs`:

```csharp
internal sealed class ProductRepository(AppDbContext dbContext)
    : EfCoreRepository<AppDbContext, Product, Guid>(dbContext), IProductRepository   // using Arcanic.Repository;
{
    public Task<bool> SkuExistsAsync(string sku, CancellationToken cancellationToken = default) =>
        Set.AnyAsync(product => product.Sku == sku, cancellationToken);
}
```

3. `Features/<Aggregates>/<Aggregates>Group.cs`:

```csharp
public sealed class ProductsGroup : IEndpointGroup<ApiV1Group>
{
    public static void Configure(IEndpointGroupDefinition group) => group.Prefix("products").Tags("Products");
}
```

4. The slices, a migration, and the tests.

## Tests

- Command handlers: one test per outcome. Substitute the repository (NSubstitute), serve it from a substitute `IUnitOfWork` (`unitOfWork.GetRepository<IProductRepository>().Returns(productRepository)`, or the project's `Support/UnitOfWorkFactory`), build domain objects through their real factories, and assert `SaveChangesAsync` was received once on success and not at all on failure. Use a `TimeProvider` substitute for the time.
- Validators: `TestValidate` from `Arcanic.FluentValidation.Testing`, then `ShouldHaveValidationErrorFor(...)` / `ShouldNotHaveAnyValidationErrors()`.
- Handlers are `internal`: the Web API project grants the test project `InternalsVisibleTo`.
- Test names `<Scenario>_<ExpectedOutcome>`, `// Arrange`, `// Act`, `// Assert` comments, a one-line `<summary>`.
- Query handlers read the database: they belong in integration tests. Endpoints only forward and aren't unit tested.
