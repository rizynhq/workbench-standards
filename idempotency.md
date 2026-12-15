# Idempotency

Retries, duplicate deliveries and double submits are normal at scale; every state change must tolerate them.

- Every operation that changes state can safely run more than once with the same input: a retry, duplicate delivery or double submit leaves the same result as one run, with no duplicate records, charges, emails or messages.
- Background jobs and queue consumers assume at-least-once delivery. They key their work on a stable identifier and skip or overwrite work already done.
- Create endpoints that clients may retry accept an idempotency key, or derive one from the request, and return the original result for a repeat.
- Writes use upserts or uniqueness constraints rather than check-then-insert, so concurrent duplicates cannot both succeed.
- Calls to external services that change state pass an idempotency key when the service supports one. When it does not, the spec says how duplicates are prevented.
- Batch jobs record their progress so a restart resumes where it stopped instead of redoing or skipping work.
