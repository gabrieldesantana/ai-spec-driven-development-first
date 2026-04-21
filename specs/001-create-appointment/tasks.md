# Tasks: Create Appointment

**Input**: Design documents from `/specs/001-create-appointment/`
**Prerequisites**: plan.md (required), spec.md (required), research.md, data-model.md, contracts/create-appointment.openapi.yaml, quickstart.md

**Tests**: Tests are REQUIRED by the constitution. This task list includes xUnit
and FluentAssertions tasks for domain rules, MediatR handlers, validation
failures, EF Core/PostgreSQL persistence, concurrency behavior, and the REST
contract.

**Organization**: Tasks are grouped by user story to enable independent implementation and testing of each story.

## Format: `[ID] [P?] [Story] Description`

- **[P]**: Can run in parallel (different files, no dependencies)
- **[Story]**: Which user story this task belongs to (e.g., US1, US2, US3)
- Include exact file paths in descriptions

## Path Conventions

- **.NET backend**: `src/AiSpec.Domain/`, `src/AiSpec.Application/`,
  `src/AiSpec.Infrastructure/`, `src/AiSpec.Api/`
- **Tests**: `tests/AiSpec.Domain.Tests/`, `tests/AiSpec.Application.Tests/`,
  `tests/AiSpec.Infrastructure.Tests/`, `tests/AiSpec.Api.Tests/`

## Phase 1: Setup (Shared Infrastructure)

**Purpose**: Project initialization and basic structure

- [ ] T001 Create `AiSpec.sln` with projects `src/AiSpec.Domain/AiSpec.Domain.csproj`, `src/AiSpec.Application/AiSpec.Application.csproj`, `src/AiSpec.Infrastructure/AiSpec.Infrastructure.csproj`, and `src/AiSpec.Api/AiSpec.Api.csproj`
- [ ] T002 Create test projects `tests/AiSpec.Domain.Tests/AiSpec.Domain.Tests.csproj`, `tests/AiSpec.Application.Tests/AiSpec.Application.Tests.csproj`, `tests/AiSpec.Infrastructure.Tests/AiSpec.Infrastructure.Tests.csproj`, and `tests/AiSpec.Api.Tests/AiSpec.Api.Tests.csproj`
- [ ] T003 Configure project references in `src/AiSpec.Application/AiSpec.Application.csproj`, `src/AiSpec.Infrastructure/AiSpec.Infrastructure.csproj`, `src/AiSpec.Api/AiSpec.Api.csproj`, and all test project `.csproj` files
- [ ] T004 Add MediatR, EF Core, Npgsql EF Core provider, xUnit, and FluentAssertions package references in the relevant `.csproj` files under `src/` and `tests/`
- [ ] T005 [P] Enable nullable reference types, implicit usings, warnings as errors, and deterministic builds in `Directory.Build.props`
- [ ] T006 [P] Add baseline formatting/editor settings in `.editorconfig`

---

## Phase 2: Foundational (Blocking Prerequisites)

**Purpose**: Core infrastructure that MUST be complete before ANY user story can be implemented

**CRITICAL**: No user story work can begin until this phase is complete

- [ ] T007 Create shared domain result/error abstractions in `src/AiSpec.Domain/Common/DomainResult.cs`
- [ ] T008 Create `AppointmentStatus` enum in `src/AiSpec.Domain/Appointments/AppointmentStatus.cs`
- [ ] T009 Create professional read model contract in `src/AiSpec.Application/Professionals/IProfessionalAvailabilityReader.cs`
- [ ] T010 Create appointment repository contract in `src/AiSpec.Application/Appointments/IAppointmentRepository.cs`
- [ ] T011 Create system clock contract in `src/AiSpec.Application/Common/IClock.cs`
- [ ] T012 Configure MediatR registration and validation/transaction pipeline hooks in `src/AiSpec.Application/DependencyInjection.cs`
- [ ] T013 Setup ASP.NET Core service registration and endpoint mapping shell in `src/AiSpec.Api/Program.cs`
- [ ] T014 Setup EF Core `AiSpecDbContext` in `src/AiSpec.Infrastructure/Persistence/AiSpecDbContext.cs`
- [ ] T015 Configure Infrastructure dependency injection in `src/AiSpec.Infrastructure/DependencyInjection.cs`
- [ ] T016 Configure API exception and validation response mapping in `src/AiSpec.Api/Middleware/ErrorHandlingMiddleware.cs`

**Checkpoint**: Foundation ready - user story implementation can now begin in parallel

---

## Phase 3: User Story 1 - Create a Valid Appointment (Priority: P1) MVP

**Goal**: A user creates a valid appointment for a professional with a start date/time and allowed duration.

**Independent Test**: Submit a future appointment within the professional's working day and 08:00-18:00 window, using duration 30, 60, or 120, with no conflicting active appointment; verify `201 Created`.

### Tests for User Story 1 (REQUIRED)

> **NOTE: Write these tests FIRST, ensure they FAIL before implementation**

- [ ] T017 [P] [US1] Add appointment duration acceptance tests in `tests/AiSpec.Domain.Tests/Appointments/AppointmentDurationTests.cs`
- [ ] T018 [P] [US1] Add appointment time range boundary tests for valid back-to-back ranges in `tests/AiSpec.Domain.Tests/Appointments/AppointmentTimeRangeTests.cs`
- [ ] T019 [P] [US1] Add successful create handler test in `tests/AiSpec.Application.Tests/Appointments/CreateAppointmentCommandHandlerTests.cs`
- [ ] T020 [P] [US1] Add REST `201 Created` contract test in `tests/AiSpec.Api.Tests/Appointments/CreateAppointmentEndpointTests.cs`

### Implementation for User Story 1

- [ ] T021 [P] [US1] Implement `AppointmentDuration` value object in `src/AiSpec.Domain/Appointments/AppointmentDuration.cs`
- [ ] T022 [P] [US1] Implement `AppointmentTimeRange` value object in `src/AiSpec.Domain/Appointments/AppointmentTimeRange.cs`
- [ ] T023 [US1] Implement `Appointment` aggregate creation behavior in `src/AiSpec.Domain/Appointments/Appointment.cs`
- [ ] T024 [US1] Implement `CreateAppointmentCommand` and response DTO in `src/AiSpec.Application/Appointments/CreateAppointment/CreateAppointmentCommand.cs`
- [ ] T025 [US1] Implement `CreateAppointmentCommandHandler` success path in `src/AiSpec.Application/Appointments/CreateAppointment/CreateAppointmentCommandHandler.cs`
- [ ] T026 [US1] Implement EF Core appointment entity mapping in `src/AiSpec.Infrastructure/Persistence/Configurations/AppointmentConfiguration.cs`
- [ ] T027 [US1] Implement appointment repository create method in `src/AiSpec.Infrastructure/Appointments/AppointmentRepository.cs`
- [ ] T028 [US1] Add appointment migration in `src/AiSpec.Infrastructure/Persistence/Migrations/`
- [ ] T029 [US1] Implement REST endpoint `POST /appointments` in `src/AiSpec.Api/Appointments/CreateAppointmentEndpoint.cs`
- [ ] T030 [US1] Wire appointment endpoint mapping in `src/AiSpec.Api/Appointments/AppointmentEndpoints.cs`

**Checkpoint**: User Story 1 is fully functional and independently testable through the REST endpoint.

---

## Phase 4: User Story 2 - Reject Invalid Appointment Details (Priority: P2)

**Goal**: Invalid appointment requests return clear validation messages and do not create appointments.

**Independent Test**: Submit missing start date/time, unsupported duration, past appointment, outside-hours, and outside-working-day requests; verify `400 Bad Request` with rule-specific messages and no created appointment.

### Tests for User Story 2 (REQUIRED)

- [ ] T031 [P] [US2] Add domain tests for invalid duration, past time, outside working hours, and outside working days in `tests/AiSpec.Domain.Tests/Appointments/AppointmentCreationRulesTests.cs`
- [ ] T032 [P] [US2] Add command validation tests in `tests/AiSpec.Application.Tests/Appointments/CreateAppointmentCommandValidationTests.cs`
- [ ] T033 [P] [US2] Add API validation response tests in `tests/AiSpec.Api.Tests/Appointments/CreateAppointmentValidationTests.cs`

### Implementation for User Story 2

- [ ] T034 [US2] Implement `ProfessionalAvailability` value object in `src/AiSpec.Domain/Professionals/ProfessionalAvailability.cs`
- [ ] T035 [US2] Add appointment creation invariant checks to `src/AiSpec.Domain/Appointments/Appointment.cs`
- [ ] T036 [US2] Implement command validator for required fields and duration values in `src/AiSpec.Application/Appointments/CreateAppointment/CreateAppointmentCommandValidator.cs`
- [ ] T037 [US2] Implement professional availability lookup in `src/AiSpec.Infrastructure/Professionals/ProfessionalAvailabilityReader.cs`
- [ ] T038 [US2] Map domain and application validation failures to HTTP `400` responses in `src/AiSpec.Api/Middleware/ErrorHandlingMiddleware.cs`

**Checkpoint**: User Stories 1 and 2 both work independently and invalid inputs are rejected with clear messages.

---

## Phase 5: User Story 3 - Reject Overlapping Appointments (Priority: P3)

**Goal**: A user cannot create an appointment that overlaps another active appointment for the same professional.

**Independent Test**: Seed active appointments and submit partial-overlap, contained-by, contains-existing, back-to-back, inactive-appointment, and simultaneous conflicting requests; verify conflicts are rejected and valid boundary cases succeed.

### Tests for User Story 3 (REQUIRED)

- [ ] T039 [P] [US3] Add overlap and adjacency domain tests in `tests/AiSpec.Domain.Tests/Appointments/AppointmentOverlapTests.cs`
- [ ] T040 [P] [US3] Add handler tests for active overlap, inactive appointment ignored, and back-to-back success in `tests/AiSpec.Application.Tests/Appointments/CreateAppointmentConflictTests.cs`
- [ ] T041 [P] [US3] Add PostgreSQL integration tests for overlap query and first-completed-request concurrency in `tests/AiSpec.Infrastructure.Tests/Appointments/AppointmentRepositoryConcurrencyTests.cs`
- [ ] T042 [P] [US3] Add API `409 Conflict` tests in `tests/AiSpec.Api.Tests/Appointments/CreateAppointmentConflictEndpointTests.cs`

### Implementation for User Story 3

- [ ] T043 [US3] Add overlap detection behavior to `src/AiSpec.Domain/Appointments/AppointmentTimeRange.cs`
- [ ] T044 [US3] Add conflict-checking method to `src/AiSpec.Application/Appointments/IAppointmentRepository.cs`
- [ ] T045 [US3] Update `CreateAppointmentCommandHandler` to reject active overlaps in `src/AiSpec.Application/Appointments/CreateAppointment/CreateAppointmentCommandHandler.cs`
- [ ] T046 [US3] Implement active-overlap query in `src/AiSpec.Infrastructure/Appointments/AppointmentRepository.cs`
- [ ] T047 [US3] Implement PostgreSQL-backed first-completed-request protection in `src/AiSpec.Infrastructure/Appointments/AppointmentRepository.cs`
- [ ] T048 [US3] Map overlap conflicts to HTTP `409` responses in `src/AiSpec.Api/Middleware/ErrorHandlingMiddleware.cs`

**Checkpoint**: All appointment creation rules are implemented, independently testable, and protected under concurrent requests.

---

## Phase 6: Polish & Cross-Cutting Concerns

**Purpose**: Improvements that affect multiple user stories

- [ ] T049 [P] Update API contract examples in `specs/001-create-appointment/contracts/create-appointment.openapi.yaml`
- [ ] T050 [P] Update quickstart verification details in `specs/001-create-appointment/quickstart.md`
- [ ] T051 Run full test suite and fix failures reported by `dotnet test`
- [ ] T052 Review Clean Architecture dependency direction in `AiSpec.sln`
- [ ] T053 Review validation and conflict messages against `specs/001-create-appointment/spec.md`
- [ ] T054 Run quickstart scenario validation from `specs/001-create-appointment/quickstart.md`

---

## Dependencies & Execution Order

### Phase Dependencies

- **Setup (Phase 1)**: No dependencies - can start immediately.
- **Foundational (Phase 2)**: Depends on Setup completion - blocks all user stories.
- **User Story 1 (Phase 3)**: Depends on Foundational and is the MVP slice.
- **User Story 2 (Phase 4)**: Depends on Foundational and can be implemented after or alongside US1 with shared command files coordinated.
- **User Story 3 (Phase 5)**: Depends on Foundational and benefits from US1 repository/handler structure.
- **Polish (Phase 6)**: Depends on all desired user stories being complete.

### User Story Dependencies

- **User Story 1 (P1)**: MVP and baseline create flow.
- **User Story 2 (P2)**: Adds validation and professional availability rules; depends on the create command shape from US1.
- **User Story 3 (P3)**: Adds conflict detection and concurrency protection; depends on appointment persistence and create handler structure from US1.

### Within Each User Story

- Tests MUST be written and fail before implementation.
- Domain behavior before Application handlers.
- Application handlers before Infrastructure adapters and API endpoints.
- API error mapping after Domain/Application failure types exist.
- Story complete before moving to next priority unless file ownership is coordinated.

### Parallel Opportunities

- T005 and T006 can run in parallel.
- T007 through T011 can run in parallel after project setup.
- US1 tests T017 through T020 can run in parallel.
- US1 value objects T021 and T022 can run in parallel.
- US2 tests T031 through T033 can run in parallel.
- US3 tests T039 through T042 can run in parallel.
- Documentation polish T049 and T050 can run in parallel.

---

## Parallel Example: User Story 1

```bash
# Launch all US1 tests together:
Task: "T017 Add appointment duration acceptance tests in tests/AiSpec.Domain.Tests/Appointments/AppointmentDurationTests.cs"
Task: "T018 Add appointment time range boundary tests in tests/AiSpec.Domain.Tests/Appointments/AppointmentTimeRangeTests.cs"
Task: "T019 Add successful create handler test in tests/AiSpec.Application.Tests/Appointments/CreateAppointmentCommandHandlerTests.cs"
Task: "T020 Add REST 201 Created contract test in tests/AiSpec.Api.Tests/Appointments/CreateAppointmentEndpointTests.cs"

# Launch independent US1 domain value objects together:
Task: "T021 Implement AppointmentDuration value object in src/AiSpec.Domain/Appointments/AppointmentDuration.cs"
Task: "T022 Implement AppointmentTimeRange value object in src/AiSpec.Domain/Appointments/AppointmentTimeRange.cs"
```

---

## Implementation Strategy

### MVP First (User Story 1 Only)

1. Complete Phase 1: Setup.
2. Complete Phase 2: Foundational.
3. Complete Phase 3: User Story 1.
4. Stop and validate `POST /appointments` creates a valid appointment.

### Incremental Delivery

1. Setup + Foundational -> buildable Clean Architecture skeleton.
2. US1 -> valid appointment creation.
3. US2 -> explicit validation and professional availability failures.
4. US3 -> overlap rejection and concurrency protection.
5. Polish -> contract, quickstart, full suite, and architecture review.

### Parallel Team Strategy

With multiple developers:

1. Team completes Setup + Foundational together.
2. Developer A owns Domain rules and Domain tests.
3. Developer B owns Application command/handler and Application tests.
4. Developer C owns Infrastructure/API integration and endpoint tests.
5. Coordinate shared files before merging handler, repository, and middleware changes.

---

## Notes

- [P] tasks = different files, no dependencies.
- [Story] label maps task to a user story for traceability.
- Tests are mandatory and should fail before implementation.
- Keep business rules in `src/AiSpec.Domain/`.
- Keep MediatR command orchestration in `src/AiSpec.Application/`.
- Keep EF Core/PostgreSQL concerns in `src/AiSpec.Infrastructure/`.
- Keep REST endpoint and HTTP response mapping in `src/AiSpec.Api/`.
