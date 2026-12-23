# HTTP APIs

- Trace one endpoint through routing, input conversion, authorization, business decisions, persistence, response and error mapping. Identify transaction boundaries and ownership of events and external calls per operation.
- For a field addition or error category change compare public contract, domain, database and client edits. Separate source definitions such as OpenAPI from generated files. Identify drift caught by existing checks.
- Do batch jobs or tests invoking the same operation require HTTP input or status concepts? Matching shapes alone justify neither splitting nor merging DTOs.
- Avoid extra forwarding layers in simple CRUD. Show whether a specific rule change can be tested without a router or database.
