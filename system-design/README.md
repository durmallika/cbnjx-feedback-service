# Customer Feedback Service — System Design

This documentation is based on the project `cbnjx-feedback-service` source archive.

## Documents
1. [System overview](01-system-overview.md)
2. [Current architecture](02-current-architecture.md)
3. [Request and processing flows](03-request-and-processing-flows.md)
4. [Data model and storage](04-data-model-and-storage.md)
5. [External AI integration](05-gemini-ai-integration.md)
6. [API design](06-api-design.md)
7. [Quality attributes and risks](07-quality-attributes-and-risks.md)
8. [Proposed improvements and ADRs](08-proposed-improvements.md)

## Scope and accuracy
The current application is a Java 21 / Spring Boot 3.2.3 MVC web application. 
It reads pre-generated sentiment feedback from a local text file, calls Google's Gemini API to generate a category 
and actionable insight for each entry, caches enhanced entries in process memory, and renders a Thymeleaf dashboard. 
It also exposes a JSON endpoint.

The project does **not** currently include a database, message broker, authentication/authorization, feedback write endpoint, or persistent cache. 
Proposed future architecture is clearly marked as proposed and should not be described as implemented.

## Quick start
- Application entry point: `FeedbackServiceApplication`
- Dashboard: `GET /`
- JSON data: `GET /getfeedback`
- Port configured: `8080`
- Input file configured in code: `sentiment_feedback_output.txt` in the process working directory
- Gemini key property: `gemini.api-key` in `application.properties`

**Credential warning:** Do not commit a real Gemini API key. 
Use an environment variable or secret manager for local/deployed configuration.
