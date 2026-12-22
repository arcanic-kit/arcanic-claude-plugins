---
name: repository
description: Arcanic.Repository reference for aggregate roots, write and read repositories, and the unit of work on EF Core, Dapper or both. Covers Entity/AggregateRoot, IRepository/IReadRepository, IUnitOfWork.GetRepository and SaveChangesAsync, transactions, registration and OpenTelemetry.
when_to_use: Code uses or should use Arcanic.Repository (AggregateRoot, Entity, IRepository, IReadRepository, IUnitOfWork, EfCoreRepository, EfCoreReadRepository, DapperRepository, AddArcanicRepository, UseEntityFrameworkCore, UseDapper), or the user asks how to persist an aggregate, add a repository query, save in one transaction, mix Dapper with EF Core, or test code that uses the unit of work.
---

# Arcanic.Repository

The repository and unit of work patterns for DDD aggregates, with a dependency-free domain layer. Docs: https://arcanic-kit.com/docs/repository/getting-started

| Package | Where | Holds |
|---|---|---|
| `Arcanic.Repository.Abstractions` | domain | `Entity<TId>`, `AggregateRoot<TId>`, `IRepository<T, TId>`, `IReadRepository<T, TId>`, `IUnitOfWork` (namespace `Arcanic.Repository.Abstractions`) |
| `Arcanic.Repository.EntityFrameworkCore` | infrastructure | `EfCoreRepository<TDbContext, T, TId>`, `EfCoreReadRepository<...>`, `UseEntityFrameworkCore<TDbContext>()` |
| `Arcanic.Repository.Dapper` (`.Dapper.Sqlite` for SQLite) | infrastructure | `DapperRepository<T, TId>`, `DapperReadRepository<T, TId>`, `UseDapper(...)` |
| `Arcanic.Repository.OpenTelemetry` | host | `AddTelemetry()` |

Every type outside the domain is in namespace `Arcanic.Repository`. EF Core and Dapper packages bring `Arcanic.Repository` with them.

## Domain

```csharp
using Arcanic.Repository.Abstractions;

public sealed class Order : AggregateRoot<Guid>
{
    private readonly List<OrderLine> _lines = [];

    private Order() { }                                                    // for EF Core
    private Order(Guid id, string customerEmail) : base(id) { CustomerEmail = customerEmail; }

    public string CustomerEmail { get; private set; } = string.Empty;
    public IReadOnlyCollection<OrderLine> Lines => _lines;

    public static Result<Order> Place(string customerEmail, /* ... */) { /* rules, then */ return new Order(Guid.NewGuid(), customerEmail); }
}

public interface IOrderRepository : IRepository<Order, Guid>                // write side: tracked, for commands
{
    Task<Order?> GetWithLinesAsync(Guid id, CancellationToken cancellationToken = default);
}

public interface IOrderReadRepository : IReadRepository<Order, Guid>        // read side: untracked, for queries
{
    Task<IReadOnlyList<Order>> ListByCustomerAsync(string email, CancellationToken cancellationToken = default);
}
```

- Built in: write side `GetByIdAsync`, `AddAsync`, `Update`, `Remove`; read side `GetByIdAsync`, `ExistsAsync`, `CountAsync`. Declare only the aggregate's own queries.
- Both `GetByIdAsync` load the **root only**: add a query (`GetWithLinesAsync`) to include children.
- Aggregates point at each other **by id**, never by navigation property.
- In the vertical-slice and modular-monolith templates, queries read the `DbContext` directly, so there are no read repositories there.

## Infrastructure (EF Core)

```csharp
using Arcanic.Repository;

internal sealed class OrderRepository(AppDbContext dbContext)
    : EfCoreRepository<AppDbContext, Order, Guid>(dbContext), IOrderRepository
{
    public Task<Order?> GetWithLinesAsync(Guid id, CancellationToken cancellationToken = default) =>
        Set.Include(order => order.Lines).FirstOrDefaultAsync(order => order.Id == id, cancellationToken);
}

internal sealed class OrderReadRepository(AppDbContext dbContext)
    : EfCoreReadRepository<AppDbContext, Order, Guid>(dbContext), IOrderReadRepository
{
    public async Task<IReadOnlyList<Order>> ListByCustomerAsync(string email, CancellationToken cancellationToken = default) =>
        await Query.Where(order => order.CustomerEmail == email).ToListAsync(cancellationToken);
}
```

Write side queries `Set` (tracked); read side queries `Query` (untracked). Every member is virtual. Repositories **never save**.

## Registration

```csharp
builder.Services.AddDbContext<AppDbContext>(options => options.UseSqlite(connectionString));   // the app registers its DbContext

builder.Services.AddArcanicRepository()                        // options: RepositoryLifetime (Scoped), IncludeInternalTypes (true)
    .UseEntityFrameworkCore<AppDbContext>()                    // the unit of work saves through AppDbContext
    .AddRepositoriesFromAssemblyContaining<AppDbContext>()     // or AddRepositoriesFromAssemblies(...), AddRepository<T>()
    .AddTelemetry();
```

Each repository is registered as its class and as every repository interface it implements. There is one `IUnitOfWork` per application.

## Using it in a handler

```csharp
public sealed class CancelOrderHandler(IUnitOfWork unitOfWork, TimeProvider timeProvider) : ICommandHandler<CancelOrderCommand, Result>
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

        await unitOfWork.SaveChangesAsync(cancellationToken);   // once, at the end: everything staged, in one transaction
        return Result.Success();
    }
}
```

- Inject `IUnitOfWork` alone and get repositories from it (same scoped instances as constructor injection). Put each in a variable named after its interface.
- **Call `Update` after adding children to a tracked root** (`orderRepository.Update(order)`): it stages the new child entities as inserts, which matters because domain-generated `Guid` keys would otherwise be taken for existing rows. Changes to already tracked entities need no `Update`.
- Removed children are deleted only when the relationship is required: configure `IsRequired()` and `OnDelete(DeleteBehavior.Cascade)`.
- To change a root, load it through the **write** side. Changing what the read side returned saves nothing.

## Transactions across several saves

```csharp
await unitOfWork.BeginTransactionAsync(cancellationToken);
try
{
    // ... SaveChangesAsync, more changes, SaveChangesAsync ...
    await unitOfWork.CommitTransactionAsync(cancellationToken);
}
catch
{
    await unitOfWork.RollbackTransactionAsync(cancellationToken);
    throw;
}
```

One transaction at a time (`HasActiveTransaction` tells). A scope that ends with it open rolls it back. Rollback clears the EF Core change tracker, so read aggregates again afterwards.

## Dapper

- Alone: `.UseDapper(_ => new NpgsqlConnection(connectionString))`, or `.UseDapperSqlite(connectionString)`.
- Next to EF Core: `.UseEntityFrameworkCore<AppDbContext>().UseDapper(factory)` (reads on their own connection) or `.UseDapper()` (shares the DbContext's connection and transaction).
- `DapperRepository` gives `GetByIdAsync` (`TableName` and `IdColumn` overridable), `ExistsAsync`, `CountAsync` and `Remove`. **You write `AddAsync` and `Update`** with `Stage("INSERT ...", entity)`. `Stage` sends nothing until `SaveChangesAsync` runs every staged statement in one transaction.
- Queries: `QueryAsync<T>(sql, ...)`, `QuerySingleOrDefaultAsync`, `ExecuteScalarAsync`. On SQLite next to EF Core, register the SQLite type handlers (`AddSqliteTypeHandlers()`), or Guid lookups find nothing.

## Testing

Substitute the repository interfaces and the unit of work (NSubstitute):

```csharp
var orderRepository = Substitute.For<IOrderRepository>();
var unitOfWork = Substitute.For<IUnitOfWork>();
unitOfWork.GetRepository<IOrderRepository>().Returns(orderRepository);
// ... act ...
await unitOfWork.Received(1).SaveChangesAsync(Arg.Any<CancellationToken>());       // success
await unitOfWork.DidNotReceive().SaveChangesAsync(Arg.Any<CancellationToken>());   // failure
```

Build domain objects through their real factories, not by reflection.
