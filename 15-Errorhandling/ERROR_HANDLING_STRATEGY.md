# Error Handling & Resilience Strategy

## Overview
This document outlines the comprehensive error handling strategy for the DIGRC application to ensure smooth user experience and proper error recovery across all services.

## Error Categories & Handling Approach

### 1. External API Errors (AI Provider - Gemini)
**Status Codes to Handle:**
- **429 (Rate Limit)** - Retry with exponential backoff, queue request if needed
- **503 (Service Unavailable)** - Retry with backoff, show "temporarily unavailable" message
- **500 (Internal Server Error)** - Retry with backoff, fallback to cached response if available
- **401/403 (Auth Errors)** - Alert admin, stop retries, show "configuration error"
- **Timeout** - Retry with shorter timeout, show "taking longer than expected"

**User Messages:**
- 429: "Our AI service is currently busy. Please try again in a moment."
- 503: "AI service is temporarily unavailable. We're working on it."
- 500: "We encountered an issue processing your request. Please try again."
- Timeout: "This request is taking longer than expected. Please try again."
- Auth: "AI service configuration error. Please contact support."

### 2. Database Errors
**MongoDB/Redis Errors:**
- Connection failures - Retry with backoff, use circuit breaker
- Query timeouts - Show "request timeout, please retry"
- Write conflicts - Show "please refresh and try again"

**User Messages:**
- Connection: "Database connection issue. Please try again in a moment."
- Timeout: "Request timed out. Please try again with a simpler query."
- Conflict: "Data was modified. Please refresh and try again."

### 3. Network Errors
**HTTP/Network Issues:**
- Connection refused - Show service unavailable
- DNS errors - Alert operations, show generic error
- SSL errors - Alert security team, show generic error

**User Messages:**
- Generic: "Network connection issue. Please check your connection and try again."

### 4. Validation Errors
**Input Validation:**
- Missing required fields - Clear field-level errors
- Invalid format - Field-specific guidance
- Business rule violations - Clear explanation

**User Messages:**
- Field-specific error messages with clear guidance

### 5. Authentication/Authorization Errors
**401/403 Responses:**
- Expired tokens - Auto-refresh if possible
- Invalid tokens - Redirect to login
- Insufficient permissions - Clear permission error

**User Messages:**
- 401: "Your session has expired. Please log in again."
- 403: "You don't have permission to perform this action."

## Service-Specific Error Codes

### AI Service (Go)
```go
const (
    ErrCodeAIProviderRateLimit = 1001
    ErrCodeAIProviderTimeout = 1002
    ErrCodeAIProviderUnavailable = 1003
    ErrCodeAIProviderAuthError = 1004
    ErrCodeAIProviderInternalError = 1005
    ErrCodeAIContextTimeout = 1006
    ErrCodeAIInvalidRequest = 1007
)
```

### API Service (PHP)
```php
const ERROR_CODE_INVALID_INPUT = 2001;
const ERROR_CODE_UNAUTHORIZED = 2002;
const ERROR_CODE_FORBIDDEN = 2003;
const ERROR_CODE_NOT_FOUND = 2004;
const ERROR_CODE_CONFLICT = 2005;
const ERROR_CODE_DATABASE_ERROR = 2006;
const ERROR_CODE_EXTERNAL_SERVICE_ERROR = 2007;
```

### Asset Service (NestJS)
```typescript
enum ErrorCode {
    ASSET_NOT_FOUND = 3001,
    ASSET_VALIDATION_ERROR = 3002,
    ASSET_DUPLICATE = 3003,
    DATABASE_ERROR = 3004,
    EXTERNAL_SERVICE_ERROR = 3005,
}
```

## Retry Strategy

### Exponential Backoff Configuration
- Initial delay: 1 second
- Max delay: 30 seconds
- Max retries: 3 for user-facing requests, 5 for background jobs
- Jitter: ±20% to prevent thundering herd

### Circuit Breaker Pattern
- Open circuit after 5 consecutive failures
- Half-open after 60 seconds
- Close circuit after 2 successful requests in half-open state

## Frontend Error Handling

### Error Display Strategy
1. **Toast Notifications** - For non-critical errors (4xx)
2. **Inline Errors** - For form validation errors
3. **Error Pages** - For critical failures (5xx, network errors)
4. **Retry UI** - For recoverable errors (429, 503, timeouts)

### User-Friendly Messages
- Never show technical error messages to end users
- Always provide actionable next steps
- Show progress indicators for retries
- Maintain user context during error recovery

## Monitoring & Alerting

### Error Metrics to Track
- Error rate by service
- Error rate by error code
- Retry success rate
- Circuit breaker state changes
- Average error recovery time

### Alert Thresholds
- Error rate > 5% over 5 minutes
- Circuit breaker opens
- Critical service unavailable > 2 minutes
- 429 rate limit errors spike

## Error Response Format

### Standard Format
```json
{
    "success": false,
    "error": {
        "code": 1001,
        "message": "User-friendly message",
        "type": "RATE_LIMIT",
        "retryable": true,
        "retryAfter": 30
    },
    "data": null,
    "timestamp": "2024-01-15T10:30:00Z"
}
```

## Implementation Priority

1. **High Priority** - AI service error handling (429, timeouts)
2. **High Priority** - Database connection resilience
3. **Medium Priority** - Frontend error handling improvements
4. **Medium Priority** - Circuit breakers for external services
5. **Low Priority** - Enhanced monitoring and alerting

