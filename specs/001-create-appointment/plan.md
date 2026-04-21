# Implementation Plan: Create Appointment

**Branch**: `001-create-appointment` | **Date**: 2026-04-20 | **Spec**: [spec.md](./spec.md)
**Input**: Feature specification from `/specs/001-create-appointment/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

Implement appointment creation for a professional through a REST endpoint. The
feature accepts a professional, start date/time, and duration, then validates
domain rules for allowed durations, professional working days, professional local
time, working hours, past appointments, and overlaps with active appointments.

The design keeps all appointment business rules in the Domain layer, coordinates
the use case through a MediatR command in Application, persists appointments with
EF Core/PostgreSQL in Infrastructure, and exposes the workflow through ASP.NET
Core Web API.

## Technical Context

**Language/Version**: .NET 10 SDK 10.0.201  
**Primary Dependencies**: ASP.NET Core Web API, MediatR, EF Core, Npgsql EF Core provider  
**Storage**: PostgreSQL via EF Core  
**Testing**: xUnit + FluentAssertions; domain unit tests, application handler tests, EF Core/PostgreSQL integration tests, API contract tests  
**Target Platform**: Backend HTTP API  
**Project Type**: .NET backend Web API  
**Performance Goals**: Appointment creation completes within normal interactive request expectations and prevents double booking under concurrent requests  
**Constraints**: Business rules stay in Domain; Application uses MediatR; Infrastructure owns EF Core/PostgreSQL; endpoint returns deterministic validation or conflict messages  
**Scale/Scope**: Single create-appointment workflow for one professional at a time; future scheduling features are out of scope

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- PASS: Domain business rules and invariants are assigned to the Appointment aggregate
  and supporting value objects/domain services.
- PASS: Clean Architecture dependency direction is preserved. Domain has no framework
  dependencies; Application owns the MediatR command and ports; Infrastructure owns
  EF Core, PostgreSQL mappings, migrations, and repository implementations; API owns
  HTTP concerns.
- PASS: Validation rules are explicit. API/Application validate request shape and
  command requirements; Domain validates business invariants.
- PASS: Test strategy uses xUnit and FluentAssertions and covers Domain rules,
  MediatR handler behavior, validation failures, persistence conflict behavior, and
  REST contract responses.
- PASS: Complexity is limited to the concurrency requirement. The plan documents a
  database-backed first-completed-request strategy in research and Infrastructure.

## Project Structure

### Documentation (this feature)

```text
specs/001-create-appointment/
  plan.md
  research.md
  data-model.md
  quickstart.md
  contracts/
    create-appointment.openapi.yaml
  tasks.md
```

### Source Code (repository root)

```text
src/
  AiSpec.Api/
  AiSpec.Application/
  AiSpec.Domain/
  AiSpec.Infrastructure/

tests/
  AiSpec.Domain.Tests/
  AiSpec.Application.Tests/
  AiSpec.Infrastructure.Tests/
  AiSpec.Api.Tests/
```

**Structure Decision**: Use the constitution's default Clean Architecture layout
with `AiSpec` as the solution/project prefix. The feature is implemented as a
vertical use-case slice across Domain, Application, Infrastructure, and API.

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| None | N/A | N/A |

## Phase 0: Research

See [research.md](./research.md).

## Phase 1: Design & Contracts

See [data-model.md](./data-model.md), [contracts/create-appointment.openapi.yaml](./contracts/create-appointment.openapi.yaml), and [quickstart.md](./quickstart.md).

## Post-Design Constitution Check

- PASS: Data model places appointment invariants in Domain types and domain services.
- PASS: REST contract stays transport-focused and does not encode EF Core concerns.
- PASS: Application command coordinates persistence through ports without owning
  business decisions.
- PASS: EF Core/PostgreSQL concurrency enforcement is isolated to Infrastructure and
  supports the Domain overlap invariant.
- PASS: Quickstart validates success, validation, boundary, overlap, and concurrency
  behavior through observable API outcomes.
