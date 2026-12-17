# How simulated payment retries work

A simulated payment begins with a bill ID and an idempotency key. The API validates the input and selects the bill within the current user's scope. It inserts a simulation attempt and records an audit event for a newly created attempt.

The schema's uniqueness rule and the insert's conflict handling let a repeated request retrieve an existing attempt. The stored mode is `simulation`. Use the API tests to see the specific handling for a key tied to a different bill. The development database can use PGlite whereas production requires the configured PostgreSQL connection.

## Source files

- [Bill and payment routes](../apps/api/src/app.ts)
- [Database schema](../packages/db/schema.ts)
- [Database selection](../apps/api/src/db.ts)
