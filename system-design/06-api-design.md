# 6. API design

## Implemented routes

| Method | Path | Behavior | Success response |
|---|---|---|---|
| `GET` | `/` | Generates summary and renders Thymeleaf dashboard | HTML view `dashboard` |
| `GET` | `/getfeedback` | Returns enhanced feedback records | JSON array |

## Dashboard route
The controller calls `generateFeedbackSummary()`, adds `summary` to the model, and returns `dashboard`. 
On `IOException`, it adds an `error` attribute and returns `error`.

## JSON route
`GET /getfeedback` returns `ResponseEntity<List<EnhancedFeedback>>`. On `IOException`, it returns HTTP 500.

## Not present
The inspected controller has no POST, PUT, PATCH, or DELETE endpoints. It does not accept new feedback submissions.
There is no pagination, filtering, or authentication configuration in the inspected source.

## Possible future API (proposal)
- `POST /api/v1/feedback`: accept a new feedback record.
- `GET /api/v1/feedback/{id}`: retrieve one feedback record.
- `GET /api/v1/feedback`: list records with pagination and filters.
- `GET /api/v1/reports/summary`: return aggregate sentiment/category/department counts.
- `POST /api/v1/feedback/{id}/reanalyze`: request AI enrichment again.

These are proposed endpoints, not current routes.
