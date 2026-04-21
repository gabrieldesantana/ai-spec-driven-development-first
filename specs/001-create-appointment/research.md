# Research: Create Appointment

## Decision: .NET 10 Web API stack

Use the locally available .NET 10 SDK with ASP.NET Core Web API for the REST
boundary.

**Rationale**: The user requested ASP.NET Core Web API, and the local environment
has SDK `10.0.201` installed. Using the installed SDK avoids an unresolved runtime
choice and keeps planning concrete.

**Alternatives considered**:

- .NET 8 LTS: viable, but not the active local SDK.
- Minimal internal-only library: rejected because the feature must be exposed
  through a REST endpoint.

## Decision: MediatR command for appointment creation

Represent the use case as `CreateAppointmentCommand` handled in Application.

**Rationale**: MediatR keeps the REST boundary thin, gives one explicit use-case
entry point, and supports validation and transaction pipeline behaviors without
moving business rules out of Domain.

**Alternatives considered**:

- Controller directly uses EF Core: rejected because it mixes transport,
  application orchestration, persistence, and business behavior.
- Domain service called directly by API: rejected because it bypasses Application
  coordination and makes cross-cutting concerns harder to test.

## Decision: Domain-owned scheduling rules

Model duration, time range, working-day availability, past-time checks, and
overlap rules as Domain behavior.

**Rationale**: The constitution requires business rules in Domain. These rules are
business invariants that must remain valid regardless of API, database, or handler
implementation.

**Alternatives considered**:

- Fluent validation only in Application: rejected because it would leave Domain
  objects capable of representing invalid appointments.
- Database-only constraints: rejected because validation messages must be clear and
  rules must be testable without persistence.

## Decision: PostgreSQL-backed first-completed-request concurrency

Use an Application transaction around conflict checking and appointment creation,
with Infrastructure enforcing first-completed-request semantics through PostgreSQL
transaction behavior and/or a conflict-safe persistence operation.

**Rationale**: The clarified rule says only the first completed request succeeds.
The Domain defines the overlap invariant; Infrastructure must protect that
invariant under concurrent writes because in-memory checks alone are insufficient.

**Alternatives considered**:

- Best-effort pre-check only: rejected because simultaneous requests could both
  pass before either write completes.
- Long-lived reservation holds: rejected because pending appointment holds are out
  of scope for this feature.

## Decision: Explicit validation and error model

Return deterministic validation responses for request-shape and business-rule
failures, and a conflict response for overlapping active appointments.

**Rationale**: The spec requires clear validation messages and the constitution
requires explicit validation. Separating validation failures from schedule
conflicts gives clients predictable outcomes.

**Alternatives considered**:

- Generic error message for all failures: rejected because it does not identify the
  violated rule.
- Exposing database exception text: rejected because it is unstable and not
  user-meaningful.

## Decision: Test coverage by layer

Use xUnit and FluentAssertions for Domain unit tests, Application handler tests,
Infrastructure integration tests, and API contract tests.

**Rationale**: Each rule has a natural layer to verify. Domain tests protect
business invariants; handler tests protect orchestration; Infrastructure tests
protect persistence and concurrency; API tests protect the REST contract.

**Alternatives considered**:

- API-only tests: rejected because they are slower and make Domain failures harder
  to diagnose.
- Domain-only tests: rejected because persistence and REST behavior are part of the
  feature outcomes.
