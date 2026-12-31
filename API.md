# Events module API contract

Base path: `/api/events` (registered when `FEATURE_EVENTS` is enabled).

| Method | Path | Request | Success | Failure |
|---|---|---|---|---|
| `GET` | `/` | None | `200 { items: PlatformEvent[] }`, sorted by `startsAt` ascending | — |
| `GET` | `/:id` | Event UUID/path id | `200 PlatformEvent` | `404 { error: "Event not found" }` |
| `POST` | `/` | `{ title, description, location, startsAt, endsAt, createdBy, communityId? }` | `201 PlatformEvent` | `400 { error: "Invalid event", issues: [...] }` |

## Validation and service rules

- `title`: 3–120 characters.
- `description`: 5–2,000 characters.
- `location`: 2–160 characters.
- `startsAt` and `endsAt`: ISO date-time strings; `endsAt` must be strictly later than `startsAt`.
- `createdBy`: non-empty string; `communityId` is optional.
- The service generates the event UUID and `createdAt` timestamp; clients must not supply either field.
- List results are ordered by start time ascending. Unknown IDs return `null` in the service and HTTP 404 through the API.

## Test coverage

- `events.service.test.ts`: generated fields, validation boundaries, malformed dates, chronological ordering, and missing IDs.
- `events.e2e.test.ts`: create/list/detail flow, invalid payload and date-range responses, 404 behavior, and module catalogue registration.
- `events.contract.test.ts`: shared API shape and membership notification integration contract.
