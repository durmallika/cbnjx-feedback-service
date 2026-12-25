# 8. Proposed improvements and architecture decisions

The following items are recommendations for a future iteration. They are not implemented in the uploaded project.

## Proposed target architecture

```mermaid
flowchart LR
    BROWSER[Browser / API client] --> WEB[Spring Boot MVC / REST]
    WEB --> APP[Feedback application service]
    APP --> DB[(PostgreSQL)]
    APP --> OUTBOX[(Outbox table)]
    OUTBOX --> Q[Queue]
    Q --> WORKER[AI enrichment worker]
    WORKER --> GEM[Gemini adapter]
    GEM --> PROVIDER[Gemini API]
    WORKER --> DB
    WEB --> DB
    WEB --> UI[Thymeleaf dashboard / JSON API]
```

## Suggested evolution path
1. **Configuration and security:** move Gemini key to environment/secret manager; add authentication and authorization.
2. **Typed AI response:** define a response DTO and parse JSON with Jackson; validate allowed categories.
3. **Testing:** unit-test file parsing, aggregation, cache behavior, and provider error handling with mocked dependencies.
4. **Persistence:** introduce a repository and relational database if feedback must be durable and queryable.
5. **Asynchronous enrichment:** process feedback outside the HTTP request path; use bounded retries and a dead-letter mechanism if a queue is introduced.
6. **Observability:** add structured logs, metrics for AI latency/error rates, and health/readiness endpoints.
7. **Frontend safety:** remove unsafe `innerHTML` interpolation for feedback values.

## Architecture decision records

### ADR-001 — Keep current architecture accurately documented
**Status:** Accepted. The current system is a Spring Boot MVC app with file-based input, Gemini enrichment, an in-memory cache, Thymeleaf dashboard, and one JSON GET endpoint.

### ADR-002 — Do not claim database persistence
**Status:** Accepted. No database dependency, entity, repository, or datasource configuration was found in the uploaded source.

### ADR-003 — Introduce persistence only when durability/query needs justify it
**Status:** Proposed. A relational store would support durable feedback records, filtering, and reporting.

### ADR-004 — Decouple AI processing from HTTP rendering
**Status:** Proposed. Background processing would reduce first-request latency and isolate provider failures.

### ADR-005 — Treat model output and feedback comments as untrusted input
**Status:** Proposed. Validate model output and safely encode user-supplied text in the dashboard.
