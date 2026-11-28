---
name: java-spring-boot
description: Apply SOLID principles, Clean Architecture, and one-type-per-file convention when designing, implementing, or reviewing Java Spring Boot projects.
---

# Java Spring Boot

Apply these shared standards in Java Spring Boot projects.

## Java runtime and language version

Target Java 25 in the build configuration and use a JDK 25 toolchain. Use virtual threads for concurrent blocking workloads and enable virtual thread support in Spring Boot applications.

Prefer the newest finalized Java 25 language features when they make Spring Boot code clearer. Use preview features only with explicit approval.

## Null safety

Use JSpecify in Spring Boot projects. Mark application packages non-null by default with `org.jspecify.annotations.NullMarked` in each package's `package-info.java`. Mark types that can legitimately hold or return null with `org.jspecify.annotations.Nullable`. Place the annotation on the specific type use, including a collection element type when the elements themselves can be null.

Configure NullAway with Error Prone in the Maven or Gradle build so nullability violations in marked code fail compilation, including in CI. Run the build to verify the configuration.

## Data and domain modeling

Prefer records for DTOs and immutable value objects. Use sealed interfaces and exhaustive switch expressions for closed sets of outcomes. Use Java 25 flexible constructor bodies when validating arguments before calling `super(...)` makes the constructor clearer.

## Configuration

Bind related settings to typed `@ConfigurationProperties` records. Register them explicitly at the configuration boundary and validate required settings at startup.

## Testing

Test observable behavior. Cover business rules with fast unit tests and use integration tests for framework wiring and behavior that depends on real infrastructure. Add a regression test when fixing a reproducible bug. Run the relevant tests after changes and report which tests ran and their outcomes.

Use JUnit Jupiter. Instantiate domain and application classes directly in unit tests. Use Mockito when a collaborator at a boundary needs to be simulated to exercise a behavior or failure path.

## Integration tests

Use Testcontainers with `@ServiceConnection` when behavior depends on a real database or broker.
