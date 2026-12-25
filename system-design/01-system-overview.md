# 1. System overview

## Purpose
The Customer Feedback Service presents pre-processed customer feedback in a web dashboard and enriches each feedback entry with an AI-generated category and actionable insight.

## Current capabilities
- Starts as a Spring Boot web application.
- Reads detailed feedback entries from `sentiment_feedback_output.txt`.
- Parses feedback ID, customer, department, date, comment, and sentiment.
- Calls Google's Gemini `generateContent` API for each feedback entry.
- Extracts `category` and `actionableInsight` from the model response.
- Builds sentiment, category, and department counts.
- Displays a Thymeleaf dashboard with charts and recent feedback.
- Exposes all enhanced feedback as JSON through `GET /getfeedback`.

## System context

```mermaid
flowchart LR
    USER[Dashboard user / API client] --> APP[Spring Boot Feedback Service]
    FILE[(sentiment_feedback_output.txt)] --> APP
    APP --> GEM[Google Gemini API]
    GEM --> APP
    APP --> UI[Thymeleaf dashboard]
    APP --> JSON[JSON response]
    UI --> USER
    JSON --> USER
```

## Current boundaries
**Implemented:** web MVC controller, service layer, model classes, local-file ingestion, Gemini integration, in-memory cache, Thymeleaf dashboard, JSON GET endpoint.

**Not implemented in the inspected source:** database persistence, user authentication, feedback submission/update endpoints, message queue, background worker, distributed cache, role-based access control, deployment/monitoring configuration.

## Main classes
- `FeedbackServiceApplication`: Spring Boot application bootstrap.
- `FeedbackController`: routes `/` and `/getfeedback`.
- `FeedbackService`: reads/parses file, enriches records, caches results, aggregates dashboard summary.
- `GeminiService`: builds Gemini request, sends HTTP call, extracts generated text.
- `FeedbackEntry`: base feedback data model.
- `EnhancedFeedback`: feedback plus category and actionable insight.
- `FeedbackSummary`: aggregate counts and five most recent entries.
