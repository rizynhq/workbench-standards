# API best practices

Ensure that API best practices are followed.

- Validate all input at the boundary and reject bad requests with a clear 4xx error.
- Paginate every endpoint that lists records; never return unbounded results.
- Use the project's existing error response shape consistently, with correct status codes.
- Stay backward compatible. If a change breaks existing clients, say so explicitly in the spec.
- Make database migrations safe on existing data: additive where possible, no data loss, and reversible or clearly one-way.
- Set timeouts on every outbound call and every long-running operation.
