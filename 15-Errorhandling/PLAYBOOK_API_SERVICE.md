# API Service (PHP) - Error Handling Implementation Playbook

## Overview
This playbook guides you through enhancing error handling in the PHP API Service (digrc-api-service).

## Implementation Steps

### Step 1: Enhance Error Handler

**File:** `local/services/digrc-api-service/module/Core/src/Handler/ErrorHandler.php`

**Current Implementation:** Basic error logging

**Enhanced Implementation:**

```php
<?php

declare(strict_types=1);

namespace Pi\Core\Handler;

use Pi\Core\Response\EscapingJsonResponse;
use Pi\Core\Service\Utility\Ip as IpUtility;
use Pi\Core\Service\UtilityService;
use Pi\Logger\Service\LoggerService;
use Psr\Http\Message\ResponseFactoryInterface;
use Psr\Http\Message\ResponseInterface;
use Psr\Http\Message\ServerRequestInterface;
use Psr\Http\Message\StreamFactoryInterface;
use Psr\Http\Server\RequestHandlerInterface;
use Psr\Log\LogLevel;
use stdClass;

class ErrorHandler implements RequestHandlerInterface
{
    // Error code constants
    const ERROR_CODE_INVALID_INPUT = 2001;
    const ERROR_CODE_UNAUTHORIZED = 2002;
    const ERROR_CODE_FORBIDDEN = 2003;
    const ERROR_CODE_NOT_FOUND = 2004;
    const ERROR_CODE_CONFLICT = 2005;
    const ERROR_CODE_DATABASE_ERROR = 2006;
    const ERROR_CODE_EXTERNAL_SERVICE_ERROR = 2007;
    const ERROR_CODE_RATE_LIMIT = 2008;
    const ERROR_CODE_TIMEOUT = 2009;
    const ERROR_CODE_INTERNAL_ERROR = 2010;

    // Error type constants
    const ERROR_TYPE_VALIDATION = 'VALIDATION_ERROR';
    const ERROR_TYPE_UNAUTHORIZED = 'UNAUTHORIZED';
    const ERROR_TYPE_FORBIDDEN = 'FORBIDDEN';
    const ERROR_TYPE_NOT_FOUND = 'NOT_FOUND';
    const ERROR_TYPE_CONFLICT = 'CONFLICT';
    const ERROR_TYPE_DATABASE = 'DATABASE_ERROR';
    const ERROR_TYPE_EXTERNAL_SERVICE = 'EXTERNAL_SERVICE_ERROR';
    const ERROR_TYPE_RATE_LIMIT = 'RATE_LIMIT';
    const ERROR_TYPE_TIMEOUT = 'TIMEOUT';
    const ERROR_TYPE_INTERNAL = 'INTERNAL_ERROR';

    protected ResponseFactoryInterface $responseFactory;
    protected StreamFactoryInterface $streamFactory;
    protected UtilityService $utilityService;
    protected LoggerService $loggerService;

    public function __construct(
        ResponseFactoryInterface $responseFactory,
        StreamFactoryInterface   $streamFactory,
        UtilityService           $utilityService,
        LoggerService            $loggerService
    ) {
        $this->responseFactory = $responseFactory;
        $this->streamFactory   = $streamFactory;
        $this->utilityService  = $utilityService;
        $this->loggerService   = $loggerService;
    }

    public function handle(ServerRequestInterface $request): ResponseInterface
    {
        $error  = $request->getAttribute('error');
        $status = $request->getAttribute('status', 500);
        $header = $request->getAttribute('header', []);

        // Normalize error structure
        $errorInfo = $this->normalizeError($error, $status);

        // Set result with enhanced error structure
        $response = new EscapingJsonResponse(
            [
                'success' => false,
                'data'   => new stdClass(),
                'error'  => [
                    'code'        => $errorInfo['code'],
                    'message'     => $errorInfo['message'],
                    'type'        => $errorInfo['type'],
                    'retryable'   => $errorInfo['retryable'],
                    'userMessage' => $errorInfo['userMessage'],
                    'retryAfter'  => $errorInfo['retryAfter'] ?? null,
                ],
                'status'   => $status,
                'timestamp' => date('c'),
            ],
            $status,
            $header
        );

        // Post-handler logic
        $this->writeRequestResponse($request, $response, $errorInfo);

        return $response;
    }

    /**
     * Normalize error information
     */
    private function normalizeError($error, int $status): array
    {
        // Default error info
        $errorInfo = [
            'code'        => self::ERROR_CODE_INTERNAL_ERROR,
            'message'     => 'An unspecified error occurred',
            'type'        => self::ERROR_TYPE_INTERNAL,
            'retryable'   => false,
            'userMessage' => 'An unexpected error occurred. Please try again later.',
            'retryAfter'  => null,
        ];

        // Extract message
        $message = is_array($error) && isset($error['message']) 
            ? $error['message'] 
            : (is_string($error) ? $error : 'An error occurred');

        // Map status codes to error codes and types
        switch ($status) {
            case 400:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_INVALID_INPUT,
                    'message'     => $message,
                    'type'        => self::ERROR_TYPE_VALIDATION,
                    'retryable'   => false,
                    'userMessage' => 'Invalid input. Please check your request and try again.',
                ];
                break;

            case 401:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_UNAUTHORIZED,
                    'message'     => $message ?: 'Unauthorized',
                    'type'        => self::ERROR_TYPE_UNAUTHORIZED,
                    'retryable'   => false,
                    'userMessage' => 'Your session has expired. Please log in again.',
                ];
                break;

            case 403:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_FORBIDDEN,
                    'message'     => $message ?: 'Forbidden',
                    'type'        => self::ERROR_TYPE_FORBIDDEN,
                    'retryable'   => false,
                    'userMessage' => "You don't have permission to perform this action.",
                ];
                break;

            case 404:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_NOT_FOUND,
                    'message'     => $message ?: 'Resource not found',
                    'type'        => self::ERROR_TYPE_NOT_FOUND,
                    'retryable'   => false,
                    'userMessage' => 'The requested resource was not found.',
                ];
                break;

            case 409:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_CONFLICT,
                    'message'     => $message ?: 'Conflict',
                    'type'        => self::ERROR_TYPE_CONFLICT,
                    'retryable'   => false,
                    'userMessage' => 'A conflict occurred. Please refresh and try again.',
                ];
                break;

            case 429:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_RATE_LIMIT,
                    'message'     => $message ?: 'Rate limit exceeded',
                    'type'        => self::ERROR_TYPE_RATE_LIMIT,
                    'retryable'   => true,
                    'userMessage' => 'Too many requests. Please try again in a moment.',
                    'retryAfter'  => 30, // seconds
                ];
                break;

            case 503:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_DATABASE_ERROR,
                    'message'     => $message ?: 'Service unavailable',
                    'type'        => self::ERROR_TYPE_DATABASE,
                    'retryable'   => true,
                    'userMessage' => 'Service is temporarily unavailable. Please try again in a moment.',
                    'retryAfter'  => 60, // seconds
                ];
                break;

            case 504:
            case 408:
                $errorInfo = [
                    'code'        => self::ERROR_CODE_TIMEOUT,
                    'message'     => $message ?: 'Request timeout',
                    'type'        => self::ERROR_TYPE_TIMEOUT,
                    'retryable'   => true,
                    'userMessage' => 'Request timed out. Please try again.',
                ];
                break;

            default:
                // Check if error array contains code/type info
                if (is_array($error)) {
                    if (isset($error['code'])) {
                        $errorInfo['code'] = $error['code'];
                    }
                    if (isset($error['type'])) {
                        $errorInfo['type'] = $error['type'];
                    }
                    if (isset($error['retryable'])) {
                        $errorInfo['retryable'] = (bool)$error['retryable'];
                    }
                    if (isset($error['userMessage'])) {
                        $errorInfo['userMessage'] = $error['userMessage'];
                    }
                    if (isset($error['retryAfter'])) {
                        $errorInfo['retryAfter'] = $error['retryAfter'];
                    }
                }
                $errorInfo['message'] = $message;
                break;
        }

        return $errorInfo;
    }

    private function writeRequestResponse(
        ServerRequestInterface $request, 
        ResponseInterface $response, 
        array $errorInfo
    ): void {
        // Get attributes
        $attributes = $request->getAttributes();

        // Get route information
        $routeMatch  = $request->getAttribute('Laminas\Router\RouteMatch');
        if (!$routeMatch) {
            return; // No route match, skip detailed logging
        }
        
        $routeParams = $routeMatch->getParams();

        // Set path
        $path = sprintf(
            '%s-%s-%s-%s',
            $routeParams['module'] ?? 'unknown',
            $routeParams['section'] ?? 'unknown',
            $routeParams['package'] ?? 'unknown',
            $routeParams['handler'] ?? 'unknown'
        );

        // Set message
        $message = $errorInfo['userMessage'];
        if (isset($routeParams['title']) && !empty($routeParams['title'])) {
            $message = sprintf('%s - %s', $errorInfo['message'], $routeParams['title']);
        }

        // Set ip class
        $ipUtility = new IpUtility([]);
        $clientIp  = $ipUtility->getClientIp();

        // Set log params (only log essential info for security)
        $params = [
            'path'        => $path,
            'message'     => $message,
            'error_code'  => $errorInfo['code'],
            'error_type'  => $errorInfo['type'],
            'retryable'   => $errorInfo['retryable'],
            'user_id'     => $attributes['account']['id'] ?? 0,
            'company_id'  => $attributes['company_authorization']['company_id'] ?? 0,
            'ip'          => $clientIp,
            'timestamp'   => $this->utilityService->getTime(),
            'time_create' => time(),
            'request'     => [
                'method'          => $request->getMethod(),
                'uri'             => (string)$request->getUri(),
                'status_code'     => $response->getStatusCode(),
            ],
        ];

        // Only log full request/response in development or for critical errors
        if (getenv('APPLICATION_ENV') === 'development' || $response->getStatusCode() >= 500) {
            $params['request']['headers'] = $request->getHeaders();
            $params['request']['queryParams'] = $request->getQueryParams();
            $params['response'] = [
                'statusCode' => $response->getStatusCode(),
                'headers'    => $response->getHeaders(),
            ];
        }

        // Set log level based on error type
        $logLevel = $response->getStatusCode() >= 500 ? LogLevel::ERROR : LogLevel::WARNING;

        // Set log
        $this->loggerService->write($params, $logLevel);
    }
}
```

### Step 2: Create Error Exception Classes

**File:** `local/services/digrc-api-service/module/Core/src/Exception/ApplicationException.php`

```php
<?php

declare(strict_types=1);

namespace Pi\Core\Exception;

use Exception;

class ApplicationException extends Exception
{
    protected int $errorCode;
    protected string $errorType;
    protected bool $retryable;
    protected ?int $retryAfter;
    protected string $userMessage;

    public function __construct(
        string $message = '',
        int $errorCode = 2010,
        string $errorType = 'INTERNAL_ERROR',
        bool $retryable = false,
        ?int $retryAfter = null,
        string $userMessage = '',
        int $code = 0,
        ?\Throwable $previous = null
    ) {
        parent::__construct($message, $code, $previous);
        
        $this->errorCode = $errorCode;
        $this->errorType = $errorType;
        $this->retryable = $retryable;
        $this->retryAfter = $retryAfter;
        $this->userMessage = $userMessage ?: $this->getDefaultUserMessage($errorCode);
    }

    public function getErrorCode(): int
    {
        return $this->errorCode;
    }

    public function getErrorType(): string
    {
        return $this->errorType;
    }

    public function isRetryable(): bool
    {
        return $this->retryable;
    }

    public function getRetryAfter(): ?int
    {
        return $this->retryAfter;
    }

    public function getUserMessage(): string
    {
        return $this->userMessage;
    }

    public function toArray(): array
    {
        return [
            'code'       => $this->errorCode,
            'message'    => $this->getMessage(),
            'type'       => $this->errorType,
            'retryable'  => $this->retryable,
            'retryAfter' => $this->retryAfter,
            'userMessage' => $this->userMessage,
        ];
    }

    protected function getDefaultUserMessage(int $errorCode): string
    {
        $messages = [
            2001 => 'Invalid input. Please check your request.',
            2002 => 'Your session has expired. Please log in again.',
            2003 => "You don't have permission to perform this action.",
            2004 => 'The requested resource was not found.',
            2005 => 'A conflict occurred. Please refresh and try again.',
            2006 => 'Database connection issue. Please try again in a moment.',
            2007 => 'External service error. Please try again.',
            2008 => 'Too many requests. Please try again in a moment.',
            2009 => 'Request timed out. Please try again.',
            2010 => 'An unexpected error occurred. Please try again later.',
        ];

        return $messages[$errorCode] ?? 'An error occurred.';
    }

    // Static factory methods
    public static function invalidInput(string $message = 'Invalid input'): self
    {
        return new self($message, 2001, 'VALIDATION_ERROR', false);
    }

    public static function unauthorized(string $message = 'Unauthorized'): self
    {
        return new self($message, 2002, 'UNAUTHORIZED', false);
    }

    public static function forbidden(string $message = 'Forbidden'): self
    {
        return new self($message, 2003, 'FORBIDDEN', false);
    }

    public static function notFound(string $message = 'Resource not found'): self
    {
        return new self($message, 2004, 'NOT_FOUND', false);
    }

    public static function conflict(string $message = 'Conflict'): self
    {
        return new self($message, 2005, 'CONFLICT', false);
    }

    public static function databaseError(string $message = 'Database error'): self
    {
        return new self($message, 2006, 'DATABASE_ERROR', true, 5);
    }

    public static function externalServiceError(string $message = 'External service error'): self
    {
        return new self($message, 2007, 'EXTERNAL_SERVICE_ERROR', true, 30);
    }

    public static function rateLimit(string $message = 'Rate limit exceeded', ?int $retryAfter = 30): self
    {
        return new self($message, 2008, 'RATE_LIMIT', true, $retryAfter);
    }

    public static function timeout(string $message = 'Request timeout'): self
    {
        return new self($message, 2009, 'TIMEOUT', true);
    }
}
```

### Step 3: Update Error Middleware

**File:** `local/services/digrc-api-service/module/Core/src/Middleware/ErrorMiddleware.php`

**Enhance to handle ApplicationException:**

```php
// In the middleware, catch ApplicationException and set appropriate attributes
if ($exception instanceof \Pi\Core\Exception\ApplicationException) {
    $request = $request->withAttribute('error', $exception->toArray());
    $request = $request->withAttribute('status', $this->getStatusCodeForErrorType($exception->getErrorType()));
    // ... rest of handling
}

private function getStatusCodeForErrorType(string $errorType): int
{
    $statusMap = [
        'VALIDATION_ERROR' => 400,
        'UNAUTHORIZED' => 401,
        'FORBIDDEN' => 403,
        'NOT_FOUND' => 404,
        'CONFLICT' => 409,
        'RATE_LIMIT' => 429,
        'DATABASE_ERROR' => 503,
        'TIMEOUT' => 504,
        'EXTERNAL_SERVICE_ERROR' => 502,
        'INTERNAL_ERROR' => 500,
    ];

    return $statusMap[$errorType] ?? 500;
}
```

### Step 4: Database Error Handling Pattern

**In your controllers/services, use try-catch with proper exceptions:**

```php
try {
    $result = $this->databaseService->query($sql, $params);
    return $result;
} catch (\PDOException $e) {
    // Check for specific database errors
    if ($e->getCode() == 'HY000' || strpos($e->getMessage(), 'Connection') !== false) {
        throw ApplicationException::databaseError('Database connection failed');
    }
    
    if (strpos($e->getMessage(), 'timeout') !== false) {
        throw ApplicationException::timeout('Database query timeout');
    }
    
    // Log full error but throw user-friendly message
    $this->logger->error('Database error', [
        'message' => $e->getMessage(),
        'code' => $e->getCode(),
    ]);
    
    throw ApplicationException::databaseError('Database operation failed');
}
```

### Step 5: External Service Call Error Handling

**When calling AI service or other external services:**

```php
try {
    $response = $this->httpClient->request('POST', $aiServiceUrl, [
        'json' => $payload,
        'timeout' => 30,
    ]);
    
    if ($response->getStatusCode() === 429) {
        $retryAfter = $response->getHeader('Retry-After')[0] ?? 30;
        throw ApplicationException::rateLimit('AI service rate limit', (int)$retryAfter);
    }
    
    if ($response->getStatusCode() >= 500) {
        throw ApplicationException::externalServiceError('AI service unavailable');
    }
    
    return json_decode($response->getBody()->getContents(), true);
    
} catch (\GuzzleHttp\Exception\RequestException $e) {
    if ($e->hasResponse()) {
        $statusCode = $e->getResponse()->getStatusCode();
        if ($statusCode === 429) {
            throw ApplicationException::rateLimit('AI service rate limit');
        }
        if ($statusCode >= 500) {
            throw ApplicationException::externalServiceError('AI service error');
        }
    }
    
    if ($e->getHandlerContext()['errno'] === CURLE_OPERATION_TIMEOUTED) {
        throw ApplicationException::timeout('AI service timeout');
    }
    
    throw ApplicationException::externalServiceError('Failed to communicate with AI service');
}
```

### Step 6: Validation Error Handling

**In controllers, validate input and throw proper exceptions:**

```php
public function validateInput(array $data): void
{
    $errors = [];
    
    if (empty($data['name'])) {
        $errors[] = 'Name is required';
    }
    
    if (!empty($data['email']) && !filter_var($data['email'], FILTER_VALIDATE_EMAIL)) {
        $errors[] = 'Invalid email format';
    }
    
    if (!empty($errors)) {
        throw ApplicationException::invalidInput(implode('; ', $errors));
    }
}
```

### Step 7: Testing Checklist

- [ ] Test 400 errors - should return proper validation error
- [ ] Test 401 errors - should return unauthorized error
- [ ] Test 403 errors - should return forbidden error
- [ ] Test 404 errors - should return not found error
- [ ] Test 429 errors - should return rate limit with retry-after
- [ ] Test 503 errors - should return service unavailable
- [ ] Test database connection failures
- [ ] Test external service failures
- [ ] Test timeout scenarios

### Step 8: Rate Limiting Enhancement

**File:** `local/services/digrc-api-service/module/Core/src/Middleware/RateLimitMiddleware.php` (if exists)

**Return proper error response when rate limit exceeded:**

```php
if ($rateLimitExceeded) {
    $request = $request->withAttribute('error', [
        'code' => 2008,
        'message' => 'Rate limit exceeded',
        'type' => 'RATE_LIMIT',
        'retryable' => true,
        'retryAfter' => $rateLimitWindow,
        'userMessage' => 'Too many requests. Please try again in a moment.',
    ]);
    $request = $request->withAttribute('status', 429);
    // Let error handler process it
}
```

## Summary

This implementation provides:
1. ✅ Enhanced error handler with proper codes and types
2. ✅ ApplicationException class for structured errors
3. ✅ User-friendly error messages
4. ✅ Retry information in responses
5. ✅ Database error handling
6. ✅ External service error handling
7. ✅ Proper HTTP status codes
8. ✅ Structured error logging

**Next Steps:**
- Implement ErrorHandler changes
- Create ApplicationException class
- Update controllers to use ApplicationException
- Add database error handling
- Test all error scenarios

