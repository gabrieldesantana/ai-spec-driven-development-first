# Quickstart: Create Appointment

## Prerequisites

- .NET SDK 10.0.201 or compatible .NET 10 SDK.
- PostgreSQL available for local integration testing.
- Solution projects following the planned layout:
  - `src/AiSpec.Api`
  - `src/AiSpec.Application`
  - `src/AiSpec.Domain`
  - `src/AiSpec.Infrastructure`
  - `tests/AiSpec.*.Tests`

## Setup

1. Configure the API connection string for PostgreSQL.
2. Apply EF Core migrations for appointments and professional availability.
3. Seed or create a professional with:
   - Local timezone
   - Configured working days
   - No active appointment from 09:00 to 09:30 on the test date

## Run

```bash
dotnet build
dotnet test
dotnet run --project src/AiSpec.Api
```

## Verify Successful Creation

```bash
curl -i -X POST http://localhost:5000/appointments \
  -H "Content-Type: application/json" \
  -d '{
    "professionalId": "9f7d13d9-3a6d-48c2-9b7b-7c91f7b7f8c1",
    "startDateTime": "2026-05-04T09:00:00",
    "durationMinutes": 30
  }'
```

Expected result:

- HTTP `201 Created`
- Response includes appointment id, professional id, start, end, duration, and
  `Active` status.

## Verify Validation Failures

Submit an unsupported duration:

```bash
curl -i -X POST http://localhost:5000/appointments \
  -H "Content-Type: application/json" \
  -d '{
    "professionalId": "9f7d13d9-3a6d-48c2-9b7b-7c91f7b7f8c1",
    "startDateTime": "2026-05-04T09:00:00",
    "durationMinutes": 45
  }'
```

Expected result:

- HTTP `400 Bad Request`
- Message lists `30`, `60`, and `120` as allowed duration values.

## Verify Boundary Behavior

- Create an active appointment from 09:00 to 09:30.
- Create another appointment from 09:30 to 10:00 for the same professional.
- Expected result: the second request succeeds because back-to-back appointments
  are allowed.

## Verify Overlap Rejection

- Ensure an active appointment exists from 10:00 to 11:00.
- Request an appointment from 10:30 to 11:00 for the same professional.
- Expected result: HTTP `409 Conflict` with a schedule conflict message.

## Verify Concurrency

- Submit two simultaneous overlapping appointment requests for the same
  professional and time.
- Expected result: only the first completed request creates an appointment; the
  later conflicting request returns HTTP `409 Conflict`.
