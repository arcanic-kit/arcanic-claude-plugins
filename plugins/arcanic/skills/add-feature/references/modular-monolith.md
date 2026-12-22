# Modular monolith

One deployable Web API made of business modules that talk only through contracts. Inside a module, use cases are vertical slices: read [vertical-slice.md](vertical-slice.md) for the slice shapes, with the differences below. Source: the `modular-monolith` template (https://github.com/arcanic-kit/Templates/tree/main/templates/modular-monolith). Replace `App` with the solution's prefix.

```
src/
  App.Shared/                        ApiV1Group, pipeline behaviors, AppDbContext and every module's migrations, IModuleModel
  App.WebApi/                        the host: adds the modules and registers what they share
  Modules/<Module>/
    App.<Module>/                    Domain/, Features/, Infrastructure/, <Module>Module.cs
    App.<Module>.Contracts/          public queries, commands and integration events other modules may use
tests/
  App.<Module>.UnitTests/            one test project per module
  App.ArchitectureTests/             the module boundaries
```

## Boundaries

- A module references `Shared`, its own `.Contracts`, and other modules' `.Contracts`, **never another module's project**. Contracts reference no project of the solution. Shared references no module. Architecture tests fail the build when this breaks.
- **Everything in a module is `internal`** except `public static class <Module>Module`. That includes commands, responses, validators, handlers and endpoints, unlike a single-project vertical slice.
- Modules reference the Arcanic `*.Abstractions` packages; only the host references the implementations.
- A module never copies another module's entity. It keeps its own view of what it needs and snapshots values it must keep.

## Add a slice to a module

Copy the module's closest slice and keep every type `internal`. A query handler reads `AppDbContext.Set<TEntity>()` directly (there is no `DbSet` per entity on the shared context), and only its own module's entities. Nothing to register: the host scans the module's assembly with `IncludeInternalTypes = true`.

## Ask another module something (synchronous)

1. In the answering module's `.Contracts`:

```csharp
public sealed record GetProductSummariesQuery(IReadOnlyCollection<Guid> Ids) : IQuery<Result<IReadOnlyList<ProductSummary>>>;

public sealed record ProductSummary(Guid Id, string Name, decimal Price, bool IsActive);
```

2. In the answering module, an internal slice without an endpoint:

```csharp
internal sealed class GetProductSummariesHandler(AppDbContext dbContext)
    : IQueryHandler<GetProductSummariesQuery, Result<IReadOnlyList<ProductSummary>>>
{
    public async Task<Result<IReadOnlyList<ProductSummary>>> HandleAsync(GetProductSummariesQuery query, CancellationToken cancellationToken = default)
    {
        var products = await dbContext.Set<Product>()
            .Where(product => query.Ids.Contains(product.Id))
            .Select(static product => new ProductSummary(product.Id, product.Name, product.Price, product.IsActive))
            .ToListAsync(cancellationToken);

        return Result.Success<IReadOnlyList<ProductSummary>>(products);
    }
}
```

3. The asking module references the `.Contracts` project, injects `IMediator`, sends the query, and maps the answer to its own types. Test it with a substitute `IMediator`.

## Publish an integration event (asynchronous fact)

1. In the publishing module's `.Contracts`: `public sealed record OrderPlacedIntegrationEvent(...) : IEvent;` with ids and values only.
2. Publish it from the command handler with `IPublisher.PublishAsync`, **after** `SaveChangesAsync`.
3. Each reacting module references the `.Contracts` project and adds an internal `IEventHandler<TEvent>` slice. The publisher doesn't know who listens.
4. Contracts are shared by several modules: add members rather than change them.

## Data

- One database, one `AppDbContext`, one unit of work for every module.
- Each module maps its entities in its own `IEntityTypeConfiguration`s, to tables prefixed with the module name (`catalog_products`), and registers an `IModuleModel` that applies them:

```csharp
public static class CatalogModule
{
    public static System.Reflection.Assembly Assembly => typeof(CatalogModule).Assembly;

    public static IHostApplicationBuilder AddCatalogModule(this IHostApplicationBuilder builder)
    {
        builder.Services.AddSingleton<IModuleModel, CatalogModel>();
        return builder;
    }

    private sealed class CatalogModel : IModuleModel
    {
        public void Configure(ModelBuilder modelBuilder) => modelBuilder.ApplyConfigurationsFromAssembly(Assembly);
    }
}
```

- No foreign key crosses modules: point at another module's data by id.
- Migrations live next to `AppDbContext` in Shared and are generated with the host as the startup project: `dotnet ef migrations add <Name> --project src/App.Shared --startup-project src/App.WebApi --output-dir Persistence/Migrations`.

## Add a module

1. `src/Modules/<Module>/App.<Module>/`: copy an existing module's `.csproj` and `<Module>Module.cs`. Grant `InternalsVisibleTo` to its test project and to `DynamicProxyGenAssembly2` (NSubstitute).
2. `App.<Module>.Contracts/` when other modules will use it.
3. In the host: a `ProjectReference`, the `Add<Module>Module()` call, and the assembly in the `modules` array of `Program.cs`.
4. `tests/App.<Module>.UnitTests/`, and add the module and its contracts to the architecture tests.
5. Add every new project to the `.slnx`, then a migration if it has tables.

## Tests

One test project per module, referencing only that module; other modules appear through their contracts, substituted. Each test project has its own `Support/` helpers.
