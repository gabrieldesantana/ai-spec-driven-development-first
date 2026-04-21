# Data Model: Create Appointment

## Appointment

Represents a scheduled time block for a professional.

### Fields

- `Id`: Unique appointment identifier.
- `ProfessionalId`: Identifier of the professional receiving the appointment.
- `StartDateTime`: Requested appointment start in the professional's local timezone.
- `DurationMinutes`: Appointment duration. Allowed values are 30, 60, and 120.
- `EndDateTime`: Derived from `StartDateTime + DurationMinutes`.
- `Status`: Appointment lifecycle state. Active appointments block overlapping
  appointments; inactive appointments do not.
- `CreatedAt`: Timestamp when the appointment was created.

### Relationships

- Many appointments belong to one professional.
- Active appointments for the same professional participate in overlap checks.

### Domain Rules

- Duration must be exactly 30, 60, or 120 minutes.
- Start date/time must not be earlier than the current time in the professional's
  local timezone.
- Appointment date must be one of the professional's configured working days.
- Appointment start must be at or after 08:00 in the professional's local timezone.
- Appointment end must be at or before 18:00 in the professional's local timezone.
- Overlap exists when requested start is before an active appointment end and
  requested end is after that active appointment start.
- Back-to-back appointments are valid when one appointment end equals another
  appointment start.

### State Transitions

```text
Requested -> Active
Active -> Inactive
```

Only `Active` appointments block new appointment creation.

## Professional

Represents the person whose schedule receives appointments.

### Fields

- `Id`: Unique professional identifier.
- `Timezone`: Local timezone used for past-time checks, working days, working
  hours, and overlap comparisons.
- `WorkingDays`: Configured days on which appointments may be created.

### Relationships

- One professional has many appointments.
- One professional defines the timezone and working days used by appointment
  creation rules.

## Value Objects

### AppointmentDuration

Encapsulates allowed duration values.

- Valid values: 30, 60, 120 minutes.
- Rejects all other values with a clear validation message.

### AppointmentTimeRange

Encapsulates start and end time calculation.

- Created from `StartDateTime` and `AppointmentDuration`.
- Provides overlap checks.
- Treats adjacent ranges as non-overlapping.

### ProfessionalAvailability

Encapsulates working-day and working-hour rules for a professional.

- Uses the professional's local timezone.
- Allows appointments only on configured working days.
- Allows appointments from 08:00 through 18:00, inclusive of an appointment ending
  exactly at 18:00.

## Persistence Notes

- EF Core mappings live in `AiSpec.Infrastructure`.
- PostgreSQL persistence must protect the first-completed-request concurrency rule.
- A migration is required for appointments if the table does not already exist.
- Conflict detection must consider only active appointments for the same
  professional.
