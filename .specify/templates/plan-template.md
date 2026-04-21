# Implementation Plan: [FEATURE]

**Branch**: `[###-feature-name]` | **Date**: [DATE] | **Spec**: [link]
**Input**: Feature specification from `/specs/[###-feature-name]/spec.md`

**Note**: This template is filled in by the `/speckit.plan` command. See `.specify/templates/plan-template.md` for the execution workflow.

## Summary

[Extract from feature spec: primary requirement + technical approach from research]

## Technical Context

<!--
  ACTION REQUIRED: Replace the content in this section with the technical details
  for the project. The structure here is presented in advisory capacity to guide
  the iteration process.
-->

**Language/Version**: [.NET version or NEEDS CLARIFICATION]  
**Primary Dependencies**: [MediatR, EF Core, ASP.NET Core components, or NEEDS CLARIFICATION]  
**Storage**: [PostgreSQL via EF Core or N/A]  
**Testing**: [xUnit + FluentAssertions; integration test approach or NEEDS CLARIFICATION]  
**Target Platform**: [backend runtime/deployment target or NEEDS CLARIFICATION]
**Project Type**: [.NET backend service/API/library or NEEDS CLARIFICATION]  
**Performance Goals**: [domain-specific, e.g., 1000 req/s, <200ms p95 or NEEDS CLARIFICATION]  
**Constraints**: [domain-specific, security, consistency, transaction, or NEEDS CLARIFICATION]  
**Scale/Scope**: [domain-specific, e.g., 10k users, 1M records, 50 endpoints or NEEDS CLARIFICATION]

## Constitution Check

*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

- Domain business rules and invariants are identified and assigned to Domain
  entities, value objects, aggregates, or domain services.
- Clean Architecture dependency direction is preserved: Domain has no framework
  dependencies; Application owns MediatR use cases; Infrastructure owns EF Core,
  PostgreSQL, migrations, and external adapters; API owns HTTP concerns.
- Validation rules are explicit and placed at the correct boundary, with
  deterministic failure behavior.
- Test strategy uses xUnit and FluentAssertions and covers Domain rules,
  MediatR handlers, validation failures, and EF Core/PostgreSQL integration
  where persistence changes are introduced.
- Readability and maintainability risks are called out, with complexity justified
  in Complexity Tracking when simpler alternatives are rejected.

## Project Structure

### Documentation (this feature)

```text
specs/[###-feature]/
  plan.md              # This file (/speckit.plan command output)
  research.md          # Phase 0 output (/speckit.plan command)
  data-model.md        # Phase 1 output (/speckit.plan command)
  quickstart.md        # Phase 1 output (/speckit.plan command)
  contracts/           # Phase 1 output (/speckit.plan command)
  tasks.md             # Phase 2 output (/speckit.tasks command - NOT created by /speckit.plan)
```

### Source Code (repository root)

<!--
  ACTION REQUIRED: Replace [Product] with the concrete solution/project prefix.
  Any deviation from this structure must be justified in Complexity Tracking.
-->

```text
src/
  [Product].Api/
  [Product].Application/
  [Product].Domain/
  [Product].Infrastructure/

tests/
  [Product].Domain.Tests/
  [Product].Application.Tests/
  [Product].Infrastructure.Tests/
  [Product].Api.Tests/
```

**Structure Decision**: [Document the selected structure and reference the real
directories captured above]

## Complexity Tracking

> **Fill ONLY if Constitution Check has violations that must be justified**

| Violation | Why Needed | Simpler Alternative Rejected Because |
|-----------|------------|-------------------------------------|
| [e.g., business rule outside Domain] | [specific reason] | [why Domain placement was not viable] |
| [e.g., infrastructure dependency in Application] | [specific reason] | [why a port/adapter was not viable] |
