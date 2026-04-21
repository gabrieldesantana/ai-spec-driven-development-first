---

description: "Task list template for feature implementation"
---

# Tasks: [FEATURE NAME]

**Input**: Design documents from `/specs/[###-feature-name]/`
**Prerequisites**: plan.md (required), spec.md (required for user stories), research.md, data-model.md, contracts/

**Tests**: Tests are REQUIRED by the constitution. Include xUnit and FluentAssertions
tasks for domain rules, MediatR handlers, validation failures, and EF Core/PostgreSQL
integration when persistence behavior changes.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **.NET backend**: `src/[Product].Domain/`, `src/[Product].Application/`,
  `src/[Product].Infrastructure/`, `src/[Product].Api/`
- **Tests**: `tests/[Product].Domain.Tests/`, `tests/[Product].Application.Tests/`,
  `tests/[Product].Infrastructure.Tests/`, `tests/[Product].Api.Tests/`
- Paths shown below assume the constitution's Clean Architecture layout - adjust
  only when plan.md documents an approved exception

<!--
  ============================================================================
  IMPORTANT: The tasks below are SAMPLE TASKS for illustration purposes only.

  The /speckit.tasks command MUST replace these with actual tasks based on:
  - User stories from spec.md (with their priorities P1, P2, P3...)
  - Feature requirements from plan.md
  - Entities from data-model.md
  - Endpoints from contracts/

  Tasks MUST be organized by user story so each story can be:
  - Implemented independently
  - Tested independently
  - Delivered as an MVP increment

  DO NOT keep these sample tasks in the generated tasks.md file.
  ============================================================================
-->

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create/verify Clean Architecture project structure per implementation plan
- [ ] T002 Initialize .NET projects with MediatR, EF Core, PostgreSQL provider, xUnit, and FluentAssertions dependencies
- [ ] T003 [P] Configure formatting, nullable reference types, analyzers, and test settings

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

Examples of foundational tasks (adjust based on your project):

- [ ] T004 Setup EF Core DbContext, PostgreSQL configuration, and migrations framework in Infrastructure
- [ ] T005 [P] Implement authentication/authorization framework at API/Application boundaries
- [ ] T006 [P] Setup API routing, middleware, and exception-to-error mapping
- [ ] T007 Create shared Domain abstractions, entities, value objects, or aggregate foundations required by all stories
- [ ] T008 Configure MediatR pipeline behaviors for validation, transactions, and logging as needed
- [ ] T009 Setup environment configuration management

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - [Title] (Priority: P1) MVP

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 1 (REQUIRED)

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T010 [P] [US1] Domain rule tests in tests/[Product].Domain.Tests/[Aggregate]Tests.cs
- [ ] T011 [P] [US1] MediatR handler and validation tests in tests/[Product].Application.Tests/[UseCase]Tests.cs
- [ ] T012 [P] [US1] EF Core/PostgreSQL integration tests in tests/[Product].Infrastructure.Tests/[Persistence]Tests.cs if persistence changes

### Implementation for User Story 1

- [ ] T013 [P] [US1] Create/update Domain aggregate, entity, or value object in src/[Product].Domain/
- [ ] T014 [P] [US1] Create explicit validation rules in src/[Product].Application/
- [ ] T015 [US1] Implement MediatR request/handler in src/[Product].Application/ (depends on T013, T014)
- [ ] T016 [US1] Implement EF Core mapping/migration in src/[Product].Infrastructure/ if persistence changes
- [ ] T017 [US1] Implement API endpoint/controller in src/[Product].Api/
- [ ] T018 [US1] Add deterministic error mapping and logging for user story 1 operations

**Checkpoint**: At this point, User Story 1 should be fully functional and testable independently

---

## Phase 4: User Story 2 - [Title] (Priority: P2)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 2 (REQUIRED)

- [ ] T019 [P] [US2] Domain rule tests in tests/[Product].Domain.Tests/[Aggregate]Tests.cs
- [ ] T020 [P] [US2] MediatR handler and validation tests in tests/[Product].Application.Tests/[UseCase]Tests.cs
- [ ] T021 [P] [US2] API or persistence integration tests in tests/[Product].Api.Tests/ or tests/[Product].Infrastructure.Tests/ as needed

### Implementation for User Story 2

- [ ] T022 [P] [US2] Create/update Domain behavior in src/[Product].Domain/
- [ ] T023 [US2] Implement MediatR request/handler in src/[Product].Application/
- [ ] T024 [US2] Implement Infrastructure persistence/adapters in src/[Product].Infrastructure/ if needed
- [ ] T025 [US2] Implement API endpoint/controller in src/[Product].Api/
- [ ] T026 [US2] Integrate with User Story 1 components (if needed)

**Checkpoint**: At this point, User Stories 1 AND 2 should both work independently

---

## Phase 5: User Story 3 - [Title] (Priority: P3)

**Goal**: [Brief description of what this story delivers]

**Independent Test**: [How to verify this story works on its own]

### Tests for User Story 3 (REQUIRED)

- [ ] T027 [P] [US3] Domain rule tests in tests/[Product].Domain.Tests/[Aggregate]Tests.cs
- [ ] T028 [P] [US3] MediatR handler and validation tests in tests/[Product].Application.Tests/[UseCase]Tests.cs
- [ ] T029 [P] [US3] API or persistence integration tests in tests/[Product].Api.Tests/ or tests/[Product].Infrastructure.Tests/ as needed

### Implementation for User Story 3

- [ ] T030 [P] [US3] Create/update Domain behavior in src/[Product].Domain/
- [ ] T031 [US3] Implement MediatR request/handler in src/[Product].Application/
- [ ] T032 [US3] Implement Infrastructure persistence/adapters in src/[Product].Infrastructure/ if needed
- [ ] T033 [US3] Implement API endpoint/controller in src/[Product].Api/

**Checkpoint**: All user stories should now be independently functional

---

[Add more user story phases as needed, following the same pattern]

---

## Phase N: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] TXXX [P] Documentation updates in docs/
- [ ] TXXX Code cleanup and refactoring
- [ ] TXXX Performance optimization across all stories
- [ ] TXXX [P] Additional xUnit/FluentAssertions tests for uncovered domain, validation, or integration paths
- [ ] TXXX Security hardening
- [ ] TXXX Run quickstart.md validation

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately
- **Foundational (Phase 2)**: Depends on Setup completion - BLOCKS all user stories
- **User Stories (Phase 3+)**: All depend on Foundational phase completion
  - User stories can then proceed in parallel (if staffed)
  - Or sequentially in priority order (P1 -> P2 -> P3)
- **Polish (Final Phase)**: Depends on all desired user stories being complete

### User Story Dependencies

- **User Story 1 (P1)**: Can start after Foundational (Phase 2) - No dependencies on other stories
- **User Story 2 (P2)**: Can start after Foundational (Phase 2) - May integrate with US1 but should be independently testable
- **User Story 3 (P3)**: Can start after Foundational (Phase 2) - May integrate with US1/US2 but should be independently testable

### Within Each User Story

- Tests MUST be written and FAIL before implementation
- Domain behavior before Application handlers
- Application handlers before Infrastructure adapters and API endpoints
- Core implementation before integration
- Story complete before moving to next priority

### Parallel Opportunities

- All Setup tasks marked [P] can run in parallel
- All Foundational tasks marked [P] can run in parallel (within Phase 2)
- Once Foundational phase completes, all user stories can start in parallel (if team capacity allows)
- All tests for a user story marked [P] can run in parallel
- Independent Domain elements within a story marked [P] can run in parallel
- Different user stories can be worked on in parallel by different team members

---

## Parallel Example: User Story 1

```bash
# Launch all tests for User Story 1 together:
Task: "Domain rule tests in tests/[Product].Domain.Tests/[Aggregate]Tests.cs"
Task: "MediatR handler and validation tests in tests/[Product].Application.Tests/[UseCase]Tests.cs"
Task: "EF Core/PostgreSQL integration tests in tests/[Product].Infrastructure.Tests/[Persistence]Tests.cs"

# Launch independent Domain elements for User Story 1 together:
Task: "Create [ValueObject] in src/[Product].Domain/[Path]/[ValueObject].cs"
Task: "Create [DomainEvent] in src/[Product].Domain/[Path]/[DomainEvent].cs"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup
2. Complete Phase 2: Foundational (CRITICAL - blocks all stories)
3. Complete Phase 3: User Story 1
4. **STOP and VALIDATE**: Test User Story 1 independently
5. Deploy/demo if ready

### Incremental Delivery

1. Complete Setup + Foundational -> Foundation ready
2. Add User Story 1 -> Test independently -> Deploy/Demo
3. Add User Story 2 -> Test independently -> Deploy/Demo
4. Add User Story 3 -> Test independently -> Deploy/Demo
5. Each story adds value without breaking previous stories

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together
2. Once Foundational is done:
   - Developer A: User Story 1
   - Developer B: User Story 2
   - Developer C: User Story 3
3. Stories complete and integrate independently

---

## Notes

- [P] tasks = different files, no dependencies
- [Story] label maps task to specific user story for traceability
- Each user story should be independently completable and testable
- Verify tests fail before implementing
- Commit after each task or logical group
- Stop at any checkpoint to validate story independently
- Avoid: vague tasks, same file conflicts, cross-story dependencies that break independence
- Avoid: business rules in handlers/controllers, EF Core concerns in Domain/Application, implicit validation
