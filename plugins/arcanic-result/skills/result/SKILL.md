---
name: result
description: Arcanic.Result reference for the Result pattern in .NET. Return Result and Result of T with typed Errors instead of throwing for expected failures, chain steps with Map, Bind, Ensure, Tap and Match, and combine several errors.
when_to_use: Code uses or should use Arcanic.Result (Result, generic Result of T, Error, ErrorType, Error.NotFound, Error.Conflict, Error.Validation, Match, Map, Bind, Result.Combine), or the user wants to replace exceptions for business failures with results, design an Errors class per aggregate (such as OrderErrors), or turn results into HTTP responses.
---

# Arcanic.Result

Expected failures (not found, invalid input, conflict) are **returned**, not thrown, so the signature shows a method can fail. Exceptions stay for the unexpected. Docs: https://arcanic-kit.com/docs/result/getting-started

`dotnet add package Arcanic.Result`: no dependencies, `using Arcanic.Result;`.

## Return a result

```csharp
public Result<User> GetUser(Guid id)
{
    var user = _users.Find(id);
    return user is null ? UserErrors.NotFound(id) : user;      // implicit conversions from Error and from the value
}

public Result Deactivate()
{
    if (!IsActive)
    {
        return UserErrors.AlreadyInactive(Id);
    }

    IsActive = false;
    return Result.Success();
}
```

- Explicit forms: `Result.Success(value)`, `Result.Failure<T>(error)`, `Result.Success()`, `Result.Failure(error)`.
- **The implicit value conversion doesn't work for interface types**: write `Result.Success<IReadOnlyList<XResponse>>(items)`.
- There is no implicit conversion from `Result` to `Result<T>`: forward a failure with `return result.Error;` or `Result.Failure<T>(result.Errors)`.
- Async methods return `Task<Result>` / `Task<Result<T>>`.

## Errors

An `Error` has a `Code`, a `Description` and a `Type`:

| Factory | Type | HTTP status (with Arcanic.Endpoints.Result) |
|---|---|---|
| `Error.Validation(code, description)` | Validation | 400 |
| `Error.Unauthorized(...)` | Unauthorized | 401 |
| `Error.Forbidden(...)` | Forbidden | 403 |
| `Error.NotFound(...)` | NotFound | 404 |
| `Error.Conflict(...)` | Conflict | 409 |
| `Error.Failure(...)` | Failure | 500 |

Keep each aggregate's or feature's errors in **one static class**, with codes `<Aggregate>.<Reason>`. Use fields for fixed errors and methods for errors that carry a value:

```csharp
public static class ProductErrors
{
    public static readonly Error InvalidPrice = Error.Validation("Product.InvalidPrice", "The price must be greater than zero.");

    public static Error NotFound(Guid id) => Error.NotFound("Product.NotFound", $"Product {id} was not found.");

    public static Error DuplicateSku(string sku) => Error.Conflict("Product.DuplicateSku", $"A product with SKU '{sku}' already exists.");
}
```

The domain never refers to HTTP: the error type is mapped to a status at the edge.

## Read a result

```csharp
if (result.IsFailure)
{
    return result.Error;        // the first error; result.Errors has all of them
}

var user = result.Value;        // only on success

string message = result.Match(
    onSuccess: user => $"Hello, {user.Name}!",
    onFailure: error => error.Description);
```

Inside a handler, forward a failed domain call as is: `var changed = product.ChangePrice(price); if (changed.IsFailure) return changed;`.

## Chaining (railway)

Each step runs only on success. A failure skips the rest and keeps all its errors.

| Method | Does |
|---|---|
| `Map(value => ...)` | transforms the value (can't fail) |
| `Bind(value => Result...)` | chains a step that can fail |
| `Ensure(predicate, error)` | fails when the condition isn't met |
| `Tap(value => ...)` / `TapError(errors => ...)` | side effect on success / on failure |
| `Match(onSuccess, onFailure)` | ends the pipeline, handling both outcomes |

```csharp
Result<string> greeting = ParseId(input)
    .Bind(users.Find)
    .Ensure(user => user.IsActive, UserErrors.Inactive)
    .Map(user => $"Hello, {user.Name}!");
```

The same methods work on `Task<Result<T>>`, plus `MapAsync`, `BindAsync`, `EnsureAsync`, `TapAsync`. Endpoints typically end with `return result.Map(dto => new XResponse(...));`.

## Several errors at once

```csharp
var validation = Result.Combine(ValidateName(name), ValidatePrice(price));

if (validation.IsFailure)
{
    return Result.Failure<Guid>(validation.Errors);
}
```

`Errors` lists every error in order (empty on success). `Error` is the first one. HTTP mapping uses the first error's type for the status.

## In ASP.NET Core

With Arcanic.Endpoints, add `Arcanic.Endpoints.Result` and `.AddResultMapping()`. An endpoint then returns `Result` / `Result<T>`, and failures become the right status. Otherwise, map `ErrorType` to a status yourself, with `Match` or a small extension, and write RFC 9457 problem details from `result.Errors`.

Versions follow .NET: 11.x for .NET 10 and 11, 10.1.0 for .NET 8 and 9.
