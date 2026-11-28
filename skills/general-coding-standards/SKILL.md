---
name: general-coding-standards
description: Apply SOLID principles, Clean Architecture, and the one-type-per-file convention when designing, implementing, or reviewing C#/.NET or Java Spring Boot projects.
---

# General Coding Standards

These standards apply to C#/.NET and Java Spring Boot projects.

## Source files

Every named class, enum, and record must live in its own source file, including types that would otherwise be nested. Declare only one named class, enum, or record per source file. The filename stem must match the type name. Obtain the user's explicit approval before making any exception.

## SOLID

Give each component a focused responsibility. Keep contracts small and specific to their callers. Preserve contract behavior across interchangeable implementations. Use abstractions at boundaries where they protect core logic or support a concrete need.

## Clean Architecture

Keep dependencies pointing inward. Keep domain and application logic independent of web frameworks, persistence, and external services. Keep controllers focused on HTTP and implement infrastructure details at the outer boundary. Use project or module boundaries where they help enforce these dependencies.

## Testing

Test observable behavior. Cover business rules with fast unit tests and use integration tests for framework wiring and behavior that depends on real infrastructure. Add a regression test when fixing a reproducible bug. Run the relevant tests after changes and report which tests ran and their outcomes.
