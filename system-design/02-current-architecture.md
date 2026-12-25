# 2. Current architecture

## Layered view

```mermaid
flowchart TB
    subgraph Presentation
      C[FeedbackController]
      T[Thymeleaf dashboard.html / error.html]
    end
    subgraph Application
      S[FeedbackService]
      G[GeminiService]
    end
    subgraph Models
      FE[FeedbackEntry]
      EF[EnhancedFeedback]
      FS[FeedbackSummary]
    end
    subgraph ExternalResources
      F[(Local sentiment_feedback_output.txt)]
      API[Google Gemini generateContent API]
    end
    C --> S
    C --> T
    S --> FE
    S --> EF
    S --> FS
    S --> F
    S --> G
    G --> API
```

## Component responsibilities

| Component | Responsibility |
|---|---|
| `FeedbackServiceApplication` | Starts Spring Boot |
| `FeedbackController` | Handles dashboard and JSON GET requests |
| `FeedbackService` | Parses source file, enriches entries, caches list, creates aggregate summary |
| `GeminiService` | Sends prompts to Gemini and extracts text from response |
| `FeedbackEntry` | Stores ID, customer, department, date, comment, sentiment |
| `EnhancedFeedback` | Extends `FeedbackEntry` with category and actionable insight |
| `FeedbackSummary` | Stores total count, sentiment/category/department maps, recent entries |
| Thymeleaf templates | Render dashboard and error page |

## Runtime characteristics
- Spring MVC handles requests on the web server.
- The first request that needs feedback loads and processes the complete file.
- Gemini calls occur sequentially in a loop in `getEnhancedFeedback()`.
- The enhanced list is cached in a singleton service field after successful completion.
- The cache is local to one application process and has no expiration or refresh mechanism.
- The source file is read from the process working directory using a relative path.
