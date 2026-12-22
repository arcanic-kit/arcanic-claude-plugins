---
name: endpoints
description: Arcanic.Endpoints reference for the REPR pattern (Request, Endpoint, Response) on ASP.NET Core Minimal APIs. Covers endpoint classes, groups, binding, the ApiResponse envelope or problem details, Result mapping, automatic validation, rate limiting, health endpoints, OpenTelemetry and testing.
when_to_use: Code uses or should use Arcanic.Endpoints (IEndpoint, IEndpointGroup, IEndpointDefinition, InGroup, AddArcanicEndpoints, MapArcanicEndpoints, ApiResponse, AddResultMapping, AddValidation), or the user asks how to declare an HTTP endpoint, route, group, binding, response format, status code or OpenAPI metadata, or how to migrate hand-written Minimal API or controller endpoints. For a whole new use case, prefer arcanic:add-feature from the arcanic plugin when it is installed.
---

# Arcanic.Endpoints

One class per endpoint on Minimal APIs: a request, an endpoint, a response. Dependencies come through the constructor. Docs: https://arcanic-kit.com/docs/endpoints/getting-started

| Package | For |
|---|---|
| `Arcanic.Endpoints` | registration, groups, binding, mapping, the default response envelope |
| `Arcanic.Endpoints.Abstractions` | interfaces only, for projects that only declare endpoints |
| `Arcanic.Endpoints.Result` | endpoints returning `Result` / `Result<T>` |
| `Arcanic.Endpoints.FluentValidation` | requests validated before the endpoint runs |
| `Arcanic.Endpoints.OpenTelemetry` | `AddTelemetry()` |
| `Arcanic.Endpoints.Security` | `AddRateLimiting()` per caller |
| `Arcanic.Endpoints.Health` | `/health` and `/alive` |

Not compatible with trimming or Native AOT yet.

## An endpoint

```csharp
using Arcanic.Endpoints;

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

- `IEndpoint<TRequest, TResponse>`; `IEndpoint<TResponse>` when there's no request (`HandleAsync(CancellationToken)`).
- In Arcanic Kit apps an endpoint has **no logic**: it sends a command or query to `IMediator` and returns the result, mapping it with `result.Map(...)` when the request and the command are different types.
- Inject `IEndpointContext` for the user (`context.User`) or the `HttpContext`.

`Configure` options: `Get/Post/Put/Patch/Delete/Methods(route)`, `InGroup<T>()`, `BindFrom(RequestSource...)`, `Name`, `Summary`, `Description`, `Tags`, `ProducesProblem(404, 409...)`, `AllowAnonymous()`, `RequireAuthorization("policy")`, `MapWhen(services => ...)`, and `Configure(builder => ...)` for anything else on the `RouteHandlerBuilder` (filters, `DisableRateLimiting()`, output caching...).

## Groups

```csharp
public sealed class ApiV1Group : IEndpointGroup
{
    public static void Configure(IEndpointGroupDefinition group) => group.Prefix("v1");
}

public sealed class ProductsGroup : IEndpointGroup<ApiV1Group>      // nested: /v1/products
{
    public static void Configure(IEndpointGroupDefinition group) => group.Prefix("products").Tags("Products");
}
```

Groups carry the prefix, OpenAPI tags, authorization (`.RequireAuthorization()`) and filters (`group.Configure(builder => ...)`).

## Binding

| Request | Read from |
|---|---|
| `GET`, `DELETE`, `HEAD`, `OPTIONS` | route values and query string (like `[AsParameters]`) |
| members marked `[FromRoute]`, `[FromQuery]`, `[FromBody]`, `[FromHeader]` | where each attribute says |
| a member of type `IFormFile` / `IFormFileCollection` | the form |
| anything else | the JSON body |

A POST with only a route value: `public sealed record CancelOrderCommand([FromRoute] Guid Id);`. A route value and a body: `public sealed record UpdateProductRequest([FromRoute] Guid Id, [FromBody] UpdateProductBody Body);`.

## Registration

```csharp
builder.Services.AddArcanicEndpoints()                 // options: EndpointLifetime, IncludeInternalTypes (false by default)
    .AddEndpointsFromAssemblyContaining<Program>()     // or AddEndpoints(assemblies), AddEndpoint<T>()
    .AddResultMapping()                                // Arcanic.Endpoints.Result
    .AddValidation()                                   // Arcanic.Endpoints.FluentValidation (validators registered with AddArcanicFluentValidation)
    .AddTelemetry()                                    // Arcanic.Endpoints.OpenTelemetry
    .AddRateLimiting()                                 // Arcanic.Endpoints.Security: 300 requests and 60 writes per minute per caller
    .AddHealthEndpoints();                             // Arcanic.Endpoints.Health: GET /health and /alive

var app = builder.Build();
app.UseAuthentication();   // if any
app.UseRateLimiter();      // after authentication, so callers are grouped by user
app.UseAuthorization();    // if any
app.MapArcanicEndpoints();
```

Internal endpoint classes (modular monolith) need `AddArcanicEndpoints(options => options.IncludeInternalTypes = true)`.

## Responses

By default every response is an `ApiResponse<TData>` envelope (`isSuccess`, `message`, `data`, `errors`, `timestamp`), and a success always has a body. With `AddResultMapping()`, a failed `Result` uses its **first error's type** for the status: Validation 400, Unauthorized 401, Forbidden 403, NotFound 404, Conflict 409, Failure or anything else 500. Change it with `AddResultMapping(o => o.StatusCodes[ErrorType.Conflict] = 422)`.

- For RFC 9457 problem details instead (and `204` for a `Result` without data): `.UseResponseFactory<ProblemDetailsEndpointResponseFactory>()` plus `builder.Services.AddProblemDetails()`.
- To customize: derive from `DefaultEndpointResponseFactory`, or implement `IEndpointResponseFactory`.
- Returning `IResult` or typed results writes them as is. Inside one, `result.ToHttpResult(context.HttpContext)` converts a `Result` in the registered format.
- An invalid request (with `AddValidation()`) gets a 400 and the endpoint isn't called.

## Testing

Endpoints are plain classes: construct one with its dependencies and call `HandleAsync`. With `Arcanic.Endpoints.Result` the test reads the `Result` directly. For `IEndpointContext`: `new EndpointContext(new DefaultHttpContext { User = user })`.

## Migrating existing endpoints

Hand-written endpoints and `MapArcanicEndpoints()` work side by side, so migrate one at a time:
- `app.MapPost("v1/products", Handler)` becomes `endpoint.Post().InGroup<ProductsGroup>()`.
- `.WithTags(...)` on every endpoint becomes `group.Tags(...)` once.
- Handler parameters become constructor parameters, and `ClaimsPrincipal` becomes `IEndpointContext.User`.
- Manual result-to-status code becomes `return result;`.
- Manual `ApiResponse<T>` wrapping and `.Produces<...>()` are no longer needed.

OpenTelemetry: spans `Handle {Endpoint}` and `Validate {Request}`, and the histogram `arcanic.endpoints.handle.duration`. Mediator and repository spans nest under them.
