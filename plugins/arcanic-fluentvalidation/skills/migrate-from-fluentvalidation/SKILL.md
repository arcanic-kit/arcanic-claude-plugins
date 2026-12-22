---
name: migrate-from-fluentvalidation
description: Migrate a .NET codebase from the FluentValidation package to Arcanic.FluentValidation. Swaps the packages, usings and registration, and checks the few API differences (nullable annotations, Configurable, CreateDescriptor).
when_to_use: The user wants to replace FluentValidation with Arcanic.FluentValidation, or a project references FluentValidation or FluentValidation.DependencyInjectionExtensions and the user asks to adopt Arcanic Kit.
argument-hint: [project or folder to migrate]
---

# Migrate from FluentValidation to Arcanic.FluentValidation

The API mirrors FluentValidation 12: validators, rules, messages, error codes, severities, property paths and tests stay the same. In most code only the `using` directives and the registration change. Docs: https://arcanic-kit.com/docs/fluentvalidation/migrating

## Steps

1. **Survey**: find `FluentValidation*` package references (including `Directory.Packages.props`), `using FluentValidation`, `AddValidatorsFrom...` calls, and any use of `DefaultValidatorOptions.Configurable`, `CreateDescriptor()`, `RuleSetsExecuted`, `LanguageManager` or custom property validators. Check that the projects target .NET 10 or 11.
2. **Packages**:
   ```bash
   dotnet remove package FluentValidation
   dotnet remove package FluentValidation.DependencyInjectionExtensions
   dotnet add package Arcanic.FluentValidation
   dotnet add package Arcanic.FluentValidation.Testing        # test projects that used FluentValidation.TestHelper
   ```
   Projects that only consume `IValidator<T>`, `ValidationResult` or `ValidationException` can reference `Arcanic.FluentValidation.Abstractions` instead. With central package management, edit `Directory.Packages.props` and the `.csproj` references without versions.
3. **Usings**:

   | FluentValidation | Arcanic.FluentValidation |
   |---|---|
   | `using FluentValidation;` | `using Arcanic.FluentValidation;` |
   | `using FluentValidation.Results;` | `using Arcanic.FluentValidation.Results;` |
   | `using FluentValidation.TestHelper;` | `using Arcanic.FluentValidation.Testing;` |

   Check `GlobalUsings.cs` and `<Using Include="FluentValidation" />` items in project files too.
4. **Registration**: `services.AddValidatorsFromAssemblyContaining<T>()` becomes `services.AddArcanicFluentValidation().AddValidatorsFromAssemblyContaining<T>()`. Lifetime and internal types are set on `AddArcanicFluentValidation(options => { options.ValidatorLifetime = ...; options.IncludeInternalTypes = true; })`.
5. **Build** and fix the differences below. Then **run the tests**.
6. Search again for `FluentValidation` without the `Arcanic.` prefix: nothing may remain except the attribution in docs, if any.

## Differences to check

- **Nullable annotations**: APIs are annotated, so new nullable warnings can appear (and fail builds with warnings as errors). On nullable properties, `SetValidator` and `ChildRules` take a validator of the **non-nullable** type, and `RuleForEach`, `ForEach` and `TransformForEach` accept nullable collections.
- `DefaultValidatorOptions.Configurable` returns `IValidationRule<T>`, and rule components expose property values as `object?`. This affects custom extension methods.
- `CreateDescriptor()` is on `AbstractValidator<T>`, not on `IValidator`.
- `ValidationResult.RuleSetsExecuted` is never `null`.
- Default messages are **English only**. If the app relied on built-in translations, add them with `LanguageManager.AddTranslation(culture, key, message)` and tell the user.
- `Transform` and `TransformForEach` (removed in FluentValidation 12) are still available, so code using them needn't change.

## Related

- An ASP.NET Core app using a validation filter or a MediatR validation behavior: with Arcanic.Endpoints, `.AddValidation()` validates every request that has a validator. See `arcanic-endpoints:endpoints`.
- Migrating MediatR at the same time: `arcanic-mediator:migrate-from-mediatr`.
