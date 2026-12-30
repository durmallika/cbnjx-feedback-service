# 4. Data model and storage

## Current models

### `FeedbackEntry`
| Field | Type | Meaning |
|---|---|---|
| `id` | `int` | Feedback identifier parsed from the text |
| `customer` | `String` | Customer label/name from the record |
| `department` | `String` | Department |
| `date` | `String` | Date text |
| `comment` | `String` | Feedback comment |
| `sentiment` | `String` | Sentiment from the input file |

### `EnhancedFeedback`
Extends `FeedbackEntry` and adds:
- `category: String`
- `actionableInsight: String`

### `FeedbackSummary`
- `totalFeedback: int`
- `sentimentCounts: Map<String, Integer>`
- `categoryCounts: Map<String, Integer>`
- `departmentCounts: Map<String, Integer>`
- `recentFeedback: List<EnhancedFeedback>` (latest five by descending numeric ID)

## Current storage
There is no database or repository layer in the uploaded source. Raw feedback is read from the local file `sentiment_feedback_output.txt`. 
Enhanced results are held in a Java `List` field in the singleton `FeedbackService` bean.

The cache is lost when the application restarts. It is not shared across multiple application instances.

## Proposed persistence model

```mermaid
erDiagram
    FEEDBACK ||--o| AI_ENRICHMENT : enriched_by
    FEEDBACK {
      int id PK
      string customer
      string department
      string feedback_date
      text comment
      string sentiment
      datetime created_at
    }
    AI_ENRICHMENT {
      bigint id PK
      int feedback_id FK
      string category
      text actionable_insight
      string model_name
      string model_version
      datetime generated_at
      string status
    }
```

The proposed model is a future option only. A relational database such as PostgreSQL could replace local-file parsing and make data durable/queryable.
