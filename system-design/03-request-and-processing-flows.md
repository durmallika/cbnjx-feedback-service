# 3. Request and processing flows

## Dashboard request

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant Controller as FeedbackController
    participant Service as FeedbackService
    participant File as Local feedback file
    participant Gemini as GeminiService / Gemini API
    User->>Browser: Open /
    Browser->>Controller: GET /
    Controller->>Service: generateFeedbackSummary()
    Service->>Service: getEnhancedFeedback()
    alt cache is empty
      Service->>File: Read sentiment_feedback_output.txt
      File-->>Service: Text contents
      Service->>Service: Parse detailed entries
      loop Each feedback entry
        Service->>Gemini: generateContent(prompt)
        Gemini->>Gemini: POST generateContent
        Gemini-->>Service: Generated JSON-like text
        Service->>Service: Extract category and insight
      end
      Service->>Service: Store enhanced list in memory
    else cache already populated
      Service-->>Service: Return cached list
    end
    Service->>Service: Aggregate counts and latest 5 entries
    Service-->>Controller: FeedbackSummary
    Controller-->>Browser: Render dashboard.html
```

## JSON request
`GET /getfeedback` calls `FeedbackService.getEnhancedFeedback()` and returns the enhanced feedback list as JSON. 
If an `IOException` occurs, the controller returns HTTP 500 with an empty body.

## Error behavior in current code
- Dashboard catches file `IOException`, adds an error message to the model, and renders `error.html`.
- JSON endpoint catches file `IOException` and returns `500 Internal Server Error`.
- `enhanceFeedback()` catches broad exceptions from Gemini processing and returns an entry marked `Error in processing` with an error message in the insight.
- Gemini service itself catches broad exceptions and returns a string beginning with `Error:`;
- the caller then attempts to parse it as generated JSON and falls back to default category/insight values.

## Performance implication
The first dashboard/JSON request may be slow because every feedback item triggers an external AI request synchronously.
Later requests are faster while the in-memory cache remains populated.
