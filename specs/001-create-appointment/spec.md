# Feature Specification: Create Appointment

**Feature Branch**: `001-create-appointment`  
**Created**: 2026-04-20  
**Status**: Draft  
**Input**: User description: "Feature: Create appointment. A user can create an appointment for a professional. Rules: The appointment must include a start date/time and a duration. Allowed durations are 30, 60, and 120 minutes. The appointment cannot overlap another active appointment for the same professional. Appointments in the past are not allowed. Appointments must be within working hours from 08:00 to 18:00. Expected outcomes: Valid appointments are created successfully. Invalid appointments return clear validation messages. Edge cases: Back-to-back appointments are allowed. Partial overlaps must be rejected. Time handling must be consistent."

## Clarifications

### Session 2026-04-20

- Q: Which timezone should define working hours and past-time checks? -> A: Professional's local timezone.
- Q: How should simultaneous booking attempts for the same professional and time be resolved? -> A: First completed request only.
- Q: Which working days should appointments be allowed on? -> A: Professional-specific working days.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Create a Valid Appointment (Priority: P1)

A user schedules an appointment for a professional by providing a start date/time
and one of the allowed durations.

**Why this priority**: This is the primary value of the feature and must work
before validation edge cases matter.

**Independent Test**: Can be fully tested by submitting a future appointment
within working hours, using an allowed duration, for a professional with no
conflicting active appointment.

**Acceptance Scenarios**:

1. **Given** a professional has no active appointment during the requested time, **When** a user creates an appointment from 09:00 to 09:30, **Then** the appointment is created successfully.
2. **Given** a professional has an active appointment from 09:00 to 09:30, **When** a user creates an appointment from 09:30 to 10:00 for the same professional, **Then** the appointment is created successfully.

---

### User Story 2 - Reject Invalid Appointment Details (Priority: P2)

A user receives clear validation messages when required appointment details are
missing, invalid, in the past, or outside working hours.

**Why this priority**: Users need immediate, understandable feedback to correct
invalid scheduling attempts.

**Independent Test**: Can be tested by submitting invalid requests and verifying
that no appointment is created and each response identifies the failing rule.

**Acceptance Scenarios**:

1. **Given** a user omits the appointment start date/time, **When** the user submits the appointment, **Then** no appointment is created and the message explains that start date/time is required.
2. **Given** a user selects a duration other than 30, 60, or 120 minutes, **When** the user submits the appointment, **Then** no appointment is created and the message lists the allowed durations.
3. **Given** a user requests an appointment before the current time, **When** the user submits the appointment, **Then** no appointment is created and the message explains that past appointments are not allowed.
4. **Given** a user requests an appointment that starts before 08:00, ends after 18:00, or falls outside the professional's working days, **When** the user submits the appointment, **Then** no appointment is created and the message explains the professional's availability.

---

### User Story 3 - Reject Overlapping Appointments (Priority: P3)

A user cannot create an appointment that overlaps another active appointment for
the same professional.

**Why this priority**: Preventing double-booking protects the professional's
schedule while preserving valid back-to-back appointments.

**Independent Test**: Can be tested by creating or identifying an active
appointment for a professional, then submitting overlapping and non-overlapping
requests for that same professional.

**Acceptance Scenarios**:

1. **Given** a professional has an active appointment from 10:00 to 11:00, **When** a user requests an appointment from 10:30 to 11:00 for that professional, **Then** no appointment is created and the message explains the schedule conflict.
2. **Given** a professional has an active appointment from 10:00 to 11:00, **When** a user requests an appointment from 09:30 to 10:30 for that professional, **Then** no appointment is created and the message explains the schedule conflict.
3. **Given** a professional has an active appointment from 10:00 to 11:00, **When** a user requests an appointment from 09:00 to 10:00 for that professional, **Then** the appointment is created successfully.

---

### Edge Cases

- Back-to-back appointments are allowed when one appointment ends exactly when the next begins.
- Partial overlaps at the beginning or end of an active appointment must be rejected.
- A requested appointment that fully contains an active appointment must be rejected.
- A requested appointment fully contained inside an active appointment must be rejected.
- Inactive appointments do not block scheduling.
- Time comparisons use the professional's local timezone for current time, working hours, and overlap checks.
- Appointments are allowed only on the professional's configured working days.
- A 120-minute appointment starting at 16:00 is valid because it ends exactly at 18:00.
- Any appointment ending after 18:00 is outside working hours and must be rejected.
- When simultaneous requests target overlapping times for the same professional, only the first completed request is created; later conflicting requests are rejected with a schedule conflict message.

## Requirements *(mandatory)*

### Functional Requirements

- **FR-001**: System MUST allow a user to create an appointment for a professional.
- **FR-002**: System MUST require a professional, a start date/time, and a duration for each appointment request.
- **FR-003**: System MUST allow only 30, 60, and 120 minute durations.
- **FR-004**: System MUST reject appointments with a start date/time earlier than the current scheduling time.
- **FR-005**: System MUST require the appointment to be on the professional's configured working days, start no earlier than 08:00, and end no later than 18:00.
- **FR-006**: System MUST reject any appointment that overlaps an active appointment for the same professional.
- **FR-007**: System MUST allow appointments that touch boundaries without overlapping, including one appointment ending exactly when another begins.
- **FR-008**: System MUST ignore inactive appointments when checking for scheduling conflicts.
- **FR-009**: System MUST create the appointment when all required rules pass.
- **FR-010**: System MUST return clear validation messages that identify each violated rule when an appointment is invalid.
- **FR-011**: System MUST apply time comparisons using the professional's local timezone across past-time validation, working-hour validation, and overlap validation.
- **FR-012**: System MUST allow only the first completed request when simultaneous requests target overlapping times for the same professional.

### Key Entities *(include if feature involves data)*

- **Appointment**: A scheduled time block for a professional, including professional, start date/time, duration, end date/time derived from start and duration, and active/inactive status.
- **Professional**: The person whose schedule receives appointments, whose active appointments determine conflict checks, and whose configured working days define allowed appointment dates.

### Business Rules & Validation *(mandatory for backend behavior)*

- **BR-001**: Appointment duration must be exactly 30, 60, or 120 minutes.
- **BR-002**: Appointment start date/time must not be in the past.
- **BR-003**: Appointment date must fall on the professional's configured working days, and appointment start and end time must fit within working hours from 08:00 through 18:00.
- **BR-004**: An appointment overlaps another active appointment for the same professional when its start is before the existing appointment end and its end is after the existing appointment start.
- **BR-005**: Adjacent appointments do not overlap when one appointment end equals the other appointment start.
- **VAL-001**: Missing start date/time must return a clear message stating that start date/time is required.
- **VAL-002**: Unsupported duration must return a clear message listing 30, 60, and 120 minutes as the allowed values.
- **VAL-003**: Past appointment requests must return a clear message stating that appointments in the past are not allowed.
- **VAL-004**: Availability violations must return a clear message stating the professional's working days and allowed scheduling window of 08:00 to 18:00.
- **VAL-005**: Overlap violations must return a clear message stating that the professional already has an active appointment during the requested time.
- **VAL-006**: Later conflicting simultaneous requests must return the same clear schedule conflict message as other overlap violations.

## Success Criteria *(mandatory)*

### Measurable Outcomes

- **SC-001**: 100% of valid appointment requests in the defined scenarios result in a created appointment.
- **SC-002**: 100% of invalid appointment requests in the defined scenarios are rejected without creating an appointment.
- **SC-003**: 100% of validation failures return a message that identifies the specific violated rule.
- **SC-004**: Back-to-back appointment scenarios are accepted in all boundary tests.
- **SC-005**: Overlap scenarios covering beginning overlap, ending overlap, full containment, and contained-by cases are rejected in all tests.

## Assumptions

- Users are already allowed to schedule appointments for the selected professional.
- The selected professional exists before an appointment can be created.
- Working hours are the same every day and are inclusive of appointments ending exactly at 18:00.
- Each professional has a local timezone used consistently for current time, working hours, working days, and overlap checks.
- Each professional has configured working days before appointments are created.
- Appointment active/inactive status already exists or can be determined by the scheduling domain.
