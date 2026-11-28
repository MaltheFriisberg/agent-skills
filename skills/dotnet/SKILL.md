---
name: dotnet
description: Apply SOLID principles, Clean Architecture, and the one-type-per-file convention when designing, implementing, or reviewing C#/.NET projects.
---

# .NET

Apply these shared standards in C#/.NET projects.

## Source files

Every named class, enum, and record must live in its own source file, including types that would otherwise be nested. Declare only one named class, enum, or record per source file. The filename stem must match the type name. Obtain the user's explicit approval before making any exception.

## SOLID

Give each component a focused responsibility. Keep contracts small and specific to their callers. Preserve contract behavior across interchangeable implementations. Use abstractions at boundaries where they protect core logic or support a concrete need.

## Clean Architecture

Keep dependencies pointing inward. Keep domain and application logic independent of web frameworks, persistence, and external services. Keep controllers focused on HTTP and implement infrastructure details at the outer boundary. Use project or module boundaries where they help enforce these dependencies.

## Runtime and language version

Target .NET 10 (`net10.0`) and use C# 14, the newest C# version supported by that target. Let the target framework select the default language version. Prefer the newest stable C# features supported by the target when they make the code clearer.

## Naming

Do not use underscores anywhere in C# class field names, including private fields, static fields, and constants. Use camelCase for private fields and PascalCase for constants.

## Data and domain modeling

Prefer records for DTOs and immutable value objects. Use `required` and `init` for caller-initialized properties where appropriate. Prefer switch expressions for straightforward branching and collection expressions when the target type is clear. Use C# 14 `field`-backed properties for small validation rules where they simplify the property.

## Null safety

Enable nullable reference types and treat nullable warnings as build errors in new projects. Use the null-forgiving operator (`!`) only when a non-null invariant is established and the compiler cannot infer it.

## Configuration

Bind related settings to typed options and validate required settings at startup with `ValidateOnStart()`.

## Testing

Test observable behavior. Cover business rules with fast unit tests and use integration tests for framework wiring and behavior that depends on real infrastructure. Add a regression test when fixing a reproducible bug. Run the relevant tests after changes and report which tests ran and their outcomes.

Prefer xUnit v3 for new projects. Use `[Fact]` for individual cases and `[Theory]` for parameterized cases. Follow the existing test framework in established projects, including MSTest where adopted.

## Integration tests

Use `WebApplicationFactory` to exercise the ASP.NET Core HTTP pipeline. When database behavior matters, use a disposable instance of the production database engine.
