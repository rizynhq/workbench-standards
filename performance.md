# Performance

Design for the load this work will meet at economically meaningful scale, and no further. The spec's Scaling section states that load; the work must handle it. For every change, ask: what breaks first as data, users or traffic grow?

General
- Memory use must not grow with data size. Loops, jobs, imports, exports and request handlers work in batches of a fixed size, so peak memory is capped however large the data gets. Code that can run out of memory as data grows is a defect.
- Nothing that grows with users or data is unbounded: every list, query result, payload, upload, queue and cache has an explicit limit, and what happens at that limit is defined.
- Capacity grows by adding instances behind a load balancer, not by giving existing instances more CPU or memory. Instances keep no state that another instance would need (sessions, queues, caches that must agree, local files).
- No speculative optimisation: do not add caches, infrastructure, denormalisation or micro-optimisations the stated load does not need. Anything added for performance names the load that requires it.

Background work
- Calls to external services and other slow work are enqueued and done in the background, batched where the service allows it. A call stays on the request path only when the response cannot be given without it, and the spec says why.
- Background jobs are bounded in batch size and concurrency.
- Calls to other services are never made one per record.

Keys and indexes (SQL datastores)
- Design a table's keys and indexes as one set, from all the queries that read it, not one index per new query.
- Use compound keys deliberately: leading columns match equality filters, then range filters or sort order, so one index serves several queries. Choose primary keys with access in mind, for example leading with the parent or tenant the rows are read by.
- Two indexes on the same table that start with the same column are usually a miss: one compound index with that column first should serve both. Where two are kept, for example partial indexes over disjoint rows, the spec records why one index cannot serve both. Before adding an index, check whether an existing one can be extended instead.
- Every new index names the queries it serves, and an index made redundant by a change is removed in the same change.
- Queries filter, join and sort on indexed columns; a new filter or sort ships with its index in a migration.

Backend
- Read and write in batches, not one statement per item.
- Keep transactions and locks short; make no outbound calls inside a transaction.

Frontend
- Render only what can be seen: lists that grow with data are paginated or virtualised.
- Fetch data once per view, not once per item, and do not refetch what has not changed.
- Debounce input that triggers requests, such as search and autosave.
- Polling and live streams have a bounded rate and pause when the page is hidden.
- New heavy dependencies and large assets need a stated reason; images are sized for where they are shown.
