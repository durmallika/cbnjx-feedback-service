# 5. Gemini AI integration

## Current behavior
`GeminiService.generateContent(prompt)`:
1. Builds a JSON request body with `contents` and `parts`.
2. Adds generation configuration (`temperature` 0.7 and `maxOutputTokens` 1024).
3. Sends an HTTP POST to the Gemini `generateContent` endpoint using `RestTemplate`.
4. Reads the first candidate's first text part and returns it.
5. Catches exceptions and returns an error string.

`FeedbackService.enhanceFeedback()` builds a prompt asking Gemini to choose one of the configured feedback categories and provide an actionable insight. 
It then uses regular expressions to extract `category` and `actionableInsight` from the response text.

## Current category choices in prompt
- Product Quality
- Customer Service
- Store Experience
- Website/App
- Delivery
- Price/Value
- Inventory/Stock
- Other

## Configuration
The API key is injected from `gemini.api-key` in `application.properties`. The checked-in file contains a placeholder value. 
Configure a real key outside source control.

## Risks and recommended improvements
- Do not commit a real API key. Prefer environment-based configuration such as `${GEMINI_API_KEY}`.
- Avoid putting API keys in URLs where they may appear in logs; use the provider's recommended authentication mechanism.
- Parse model output with Jackson into a typed DTO rather than regex.
- Treat model output as untrusted data; validate category against an allowlist and enforce output length.
- Add request timeouts, bounded retries for transient failures, and rate-limit handling.
- Avoid logging raw customer comments or full provider responses.
- Record model identifier and generation timestamp for traceability.
- Consider batching or asynchronous processing to avoid making many sequential AI calls during a page request.
