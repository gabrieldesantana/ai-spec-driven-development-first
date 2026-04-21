<!--
Sync Impact Report
Version change: template -> 1.0.0
Modified principles:
- [PRINCIPLE_1_NAME] -> I. Domain Rules Own Business Behavior
- [PRINCIPLE_2_NAME] -> II. Clean Architecture Boundaries
- [PRINCIPLE_3_NAME] -> III. Explicit Validation
- [PRINCIPLE_4_NAME] -> IV. Strong Automated Testing
- [PRINCIPLE_5_NAME] -> V. Readable and Maintainable Delivery
Added sections:
- Technology Standards
- Development Workflow
Removed sections:
- None
Templates requiring updates:
- UPDATED: .specify/templates/plan-template.md
- UPDATED: .specify/templates/spec-template.md
- UPDATED: .specify/templates/tasks-template.md
- N/A: .specify/templates/commands/*.md (directory not present)
- REVIEWED: AGENTS.md (no change required)
Follow-up TODOs:
- None
-->
# AiSpec Constitution

## Core Principles

### I. Domain Rules Own Business Behavior
Business rules, invariants, entity behavior, value-object validation, domain events,
and domain services MUST live in the Domain layer. Application handlers MAY
coordinate use cases, transactions, authorization decisions, and integration with
infrastructure, but they MUST NOT contain business decisions that belong to the
domain model. Infrastructure MUST NOT bypass domain behavior when creating,
updating, or deleting domain state.

Rationale: keeping behavior in the domain makes rules explicit, testable, and
independent of frameworks, databases, and transport mechanisms.

### II. Clean Architecture Boundaries
The solution MUST preserve inward dependencies: API/Presentation depends on
Application, Application depends on Domain abstractions, and Infrastructure
implements Application or Domain contracts. Domain MUST have no dependencies on
MediatR, EF Core, ASP.NET Core, PostgreSQL, or other infrastructure frameworks.
MediatR requests, handlers, and pipeline behaviors belong in Application. EF Core
DbContext, entity configurations, migrations, repositories, and PostgreSQL-specific
code belong in Infrastructure.

Rationale: explicit boundaries keep business behavior portable and make framework
changes or persistence changes local to the outer layers.

### III. Explicit Validation
Every command, query, API input, and persisted domain mutation MUST define explicit
validation rules at the correct layer. Input shape and use-case validation belong
in Application or API boundaries; invariants that protect business correctness
belong in Domain. Validation failures MUST return deterministic, user-meaningful
errors and MUST be covered by automated tests. Implicit validation through database
exceptions, null-reference failures, or undocumented conventions is not acceptable.

Rationale: explicit validation prevents accidental behavior, improves readability,
and makes failure paths testable.

### IV. Strong Automated Testing
Production behavior MUST be protected by automated tests using xUnit and
FluentAssertions. Domain rules MUST have focused unit tests. MediatR handlers and
validation paths MUST have use-case tests. EF Core/PostgreSQL behavior, migrations,
and external boundaries MUST have integration tests when persistence or contracts
are affected. Tests MUST be deterministic, isolated, readable, and part of the
definition of done for every feature.

Rationale: high-confidence tests allow the architecture to evolve while preserving
business behavior and data correctness.

### V. Readable and Maintainable Delivery
Code MUST optimize for clarity over cleverness. Names MUST reflect domain language,
methods MUST remain small enough to understand directly, and abstractions MUST be
introduced only when they remove real duplication or protect a real boundary.
Features MUST be delivered in independently testable slices through clear MediatR
requests, explicit contracts, and minimal infrastructure coupling. Complex choices
MUST be documented in the plan with the simpler alternative considered.

Rationale: maintainable systems make future changes cheaper and reduce the risk of
misplacing business behavior.

## Technology Standards

The backend stack is .NET with Clean Architecture, Domain-Driven Design, MediatR,
EF Core, PostgreSQL, xUnit, and FluentAssertions. The default solution layout is:

```text
src/
  <Product>.Api/
  <Product>.Application/
  <Product>.Domain/
  <Product>.Infrastructure/
tests/
  <Product>.Domain.Tests/
  <Product>.Application.Tests/
  <Product>.Infrastructure.Tests/
  <Product>.Api.Tests/
```

Domain projects MUST contain entities, value objects, aggregates, domain events,
domain services, specifications when needed, and business exceptions. Application
projects MUST contain MediatR requests and handlers, validators, DTOs, behavior
pipelines, ports, and transaction orchestration. Infrastructure projects MUST
contain EF Core persistence, PostgreSQL configuration, external service adapters,
and implementations of ports. API projects MUST contain controllers or endpoints,
request/response mapping, authentication integration, and HTTP concerns.

EF Core mappings MUST be explicit. PostgreSQL-specific behavior MUST remain in
Infrastructure. Migrations MUST be reviewed with the same care as code because
they change production data shape.

## Development Workflow

Every feature plan MUST pass the Constitution Check before implementation work
starts. The plan MUST identify affected aggregates, business rules, validation
rules, MediatR requests/handlers, persistence changes, and required tests.

Tasks MUST be organized so domain behavior and tests can be implemented before
outer-layer wiring. A feature is complete only when the relevant test suite passes,
validation failures are covered, EF Core changes have migrations or an explicit
no-migration rationale, and no layer violates dependency direction.

Code review MUST verify domain rule placement, architecture boundaries, validation
coverage, readability, and automated tests. Any intentional exception MUST be
documented in the plan's Complexity Tracking section with a concrete reason and
the simpler alternative that was rejected.

## Governance

This constitution supersedes conflicting local conventions, generated templates,
and feature-level plans. Amendments MUST be made by updating this file and any
dependent templates in the same change. Each amendment MUST include a Sync Impact
Report describing version changes, affected principles, template updates, and
follow-up work.

Versioning follows semantic versioning:

- MAJOR: backward-incompatible governance changes or removed/redefined principles.
- MINOR: new principles, new mandatory sections, or materially expanded guidance.
- PATCH: clarifications, wording improvements, and non-semantic corrections.

Compliance review is required during planning, task generation, implementation,
and code review. Plans and pull requests that violate a principle MUST either be
changed to comply or document an approved exception in Complexity Tracking.

**Version**: 1.0.0 | **Ratified**: 2026-04-20 | **Last Amended**: 2026-04-20
