# 7. Quality attributes and risks

## Current strengths
- Clear separation between controller, service, AI integration, and model classes.
- Spring Boot and Thymeleaf provide a straightforward web application structure.
- The JSON endpoint makes enriched records available to clients beyond the HTML dashboard.
- A process-local cache avoids repeating Gemini calls on every request after initial load.

## Current limitations and risks

| Area | Current observation | Impact |
|---|---|---|
| Latency | AI calls are sequential during first load | Slow first request as file size grows |
| Availability | Dashboard enrichment depends on Gemini availability | AI provider errors affect enrichment |
| Durability | Input is a local file; cache is in memory | No durable application-managed data store |
| Scaling | Cache is per JVM | Multiple instances can repeat AI calls and diverge |
| Security | No authentication/authorization visible | Endpoints are not protected in the inspected code |
| Secrets | API key property is configured in application properties | Real secrets must not be committed |
| Input parsing | Regex parser reads a formatted report | Format changes can break ingestion |
| AI output | Regex extracts fields from generated text | Formatting variations can cause parse failures |
| Web output | Dashboard JavaScript builds HTML with `innerHTML` and interpolates feedback fields | Untrusted text may create an XSS risk |
| Testing | Included test checks Spring context startup | Business and integration paths have limited test coverage in supplied tests |

## Recommended controls
- Move AI enrichment out of the synchronous page request; use a worker or background executor.
- Add persistent storage and a repository abstraction.
- Add authentication and authorization before exposing customer feedback.
- Use DTO validation, pagination, and bounded payload sizes.
- Escape untrusted content or render values with safe DOM APIs; avoid interpolating values into `innerHTML`.
- Add structured logs, correlation IDs, metrics, and health checks.
- Add unit tests for parsing, aggregation, error handling, and AI response parsing; mock Gemini in tests.
- Define retention and access policies for customer comments and identifiers.
