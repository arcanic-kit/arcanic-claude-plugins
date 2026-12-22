---
name: validation
description: Arcanic.FluentValidation reference for writing, registering and testing validators in .NET (AbstractValidator, RuleFor, built-in rules, conditions, nested and collection rules, async rules, TestValidate), and wiring them to endpoints or the mediator.
when_to_use: Code uses or should use Arcanic.FluentValidation (AbstractValidator, RuleFor, RuleForEach, IValidator, AddArcanicFluentValidation, TestValidate), or the user asks to validate a request, command or model, or to test a validator. For moving off the original FluentValidation package, use arcanic-fluentvalidation:migrate-from-fluentvalidation.
---

# Arcanic.FluentValidation

Strongly typed validation rules in fluent C#, with the same API as FluentValidation 12, annotated for nullable reference types. Docs: https://arcanic-kit.com/docs/fluentvalidation/getting-started

```bash
dotnet add package Arcanic.FluentValidation
dotnet add package Arcanic.FluentValidation.Testing   # test projects
```

`Arcanic.FluentValidation.Abstractions` holds `IValidator<T>`, `ValidationResult` and `ValidationException`, for projects that consume validators without defining rules.

## A validator

```csharp
using Arcanic.FluentValidation;

public sealed class PlaceOrderValidator : AbstractValidator<PlaceOrderCommand>
{
    public PlaceOrderValidator()
    {
        RuleFor(static command => command.CustomerEmail).NotEmpty().EmailAddress().MaximumLength(320);
        RuleFor(static command => command.Lines).NotEmpty();
        RuleForEach(static command => command.Lines).SetValidator(new PlaceOrderLineValidator());
    }
}
```

**In Arcanic Kit apps, validators check the request's shape** (required, lengths, ranges, formats). Business rules (uniqueness, state transitions, anything needing the database) stay in the domain and handlers and return a `Result`, even when a validator repeats a rule.

## Rules worth knowing

- Built-in: `NotNull`, `NotEmpty`, `Length`, `MinimumLength`, `MaximumLength`, `Matches`, `EmailAddress`, `Equal`, `NotEqual`, `LessThan(OrEqualTo)`, `GreaterThan(OrEqualTo)`, `InclusiveBetween`, `ExclusiveBetween`, `IsInEnum`, `IsEnumName`, `PrecisionScale`, `Must`, `MustAsync`, `Custom`.
- **Most validators treat `null` as valid**: add `NotNull()` or `NotEmpty()` to require a value.
- Options apply to the validator just before them: `.WithMessage("...{PropertyName}...")`, `.WithName(...)`, `.WithErrorCode(...)`, `.WithSeverity(...)`.
- Conditions: `.When(x => ...)` / `.Unless(...)` on one rule, or `When(x => ..., () => { ... }).Otherwise(() => { ... })` on a block.
- Nested: `RuleFor(x => x.Address).SetValidator(new AddressValidator())` or `.ChildRules(a => a.RuleFor(...))`. Collections: `RuleForEach(...)` or `.ForEach(...)`. Reuse: `Include(new OtherValidator())`.
- Cascade: `RuleLevelCascadeMode = CascadeMode.Stop;` stops a rule at its first failure.
- Async rules (`MustAsync`, `WhenAsync`, `CustomAsync`) require `ValidateAsync`; `Validate` throws.

## Registration

```csharp
builder.Services
    .AddArcanicFluentValidation(options =>
    {
        options.ValidatorLifetime = ServiceLifetime.Singleton;   // validators are stateless; default is Scoped
        options.IncludeInternalTypes = true;                     // when validators are internal (modular monolith)
    })
    .AddValidatorsFromAssemblyContaining<Program>();             // or AddValidatorsFromAssembly / AddValidatorsFromAssemblies
```

Every validator is registered as `IValidator<T>` and as itself. A validator that injects scoped services must not be a singleton.

## Where validation runs

- **With Arcanic.Endpoints** (the kit's default): add `Arcanic.Endpoints.FluentValidation` and `.AddValidation()` on `AddArcanicEndpoints()`. Every endpoint whose request type has an `IValidator<TRequest>` is validated before it runs, and an invalid request gets a 400 with every message. There's nothing to call in the endpoint.
- **In a handler, returning a `Result`**: inject `IValidator<TCommand>`, `ValidateAsync`, and map failures with `Error.Validation(failure.PropertyName, failure.ErrorMessage)` into `Result.Failure<T>(errors)`.
- **In a mediator pipeline behavior**: an `ICommandPipelineBehavior<TCommand, TResponse>` that injects `IEnumerable<IValidator<TCommand>>`, collects failures and throws `ValidationException`. An exception handler turns that into a 400.

Use one of these per app, not several.

## Testing

```csharp
using Arcanic.FluentValidation.Testing;

var result = new PlaceOrderValidator().TestValidate(new PlaceOrderCommand("not-an-email", [line]));

result.ShouldHaveValidationErrorFor(static command => command.CustomerEmail);
result.ShouldNotHaveValidationErrorFor(static command => command.Lines);
// or: result.ShouldNotHaveAnyValidationErrors();
// chains: .WithErrorCode("EmailValidator"), .WithErrorMessage(...), .Only()
```

Write one test for a valid request, then one per rule that can fail. Collection items use paths like `x => x.Lines[0].Quantity`.

## Messages and localization

Default messages are in English. Add translations with `new LanguageManager().AddTranslation("fr", "NotEmptyValidator", "...")` assigned to `ValidatorOptions.Global.LanguageManager` at startup.
