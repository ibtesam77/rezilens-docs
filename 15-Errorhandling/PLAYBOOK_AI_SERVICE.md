# AI Service (Go) - Error Handling Implementation Playbook

## Overview
This playbook guides you through implementing comprehensive error handling and resilience in the AI Service (digrc-ai-core).

## Implementation Steps

### Step 1: Error Models (✅ Already Created)
**File:** `local/services/digrc-ai-core/models/error.go`

**Status:** Already implemented with error codes 1000-3999

**Action Items:**
- Review and customize error messages for your use case
- Add any service-specific error codes if needed

### Step 2: Retry Utility (✅ Already Created)
**File:** `local/services/digrc-ai-core/etc/retry/retry.go`

**What it does:**
- Exponential backoff with jitter
- Configurable retry attempts
- Respects retry-after headers
- Context-aware cancellation

**Action Items:**
- Test retry logic with different failure scenarios
- Adjust retry configuration based on your needs

### Step 3: Circuit Breaker (✅ Already Created)
**File:** `local/services/digrc-ai-core/etc/circuitbreaker/circuitbreaker.go`

**What it does:**
- Prevents cascading failures
- Auto-recovery after failures
- State monitoring

**Action Items:**
- Initialize circuit breaker instances for Gemini API
- Add monitoring/logging when circuit opens/closes

### Step 4: Enhanced Gemini Client Error Handling

**File:** `local/services/digrc-ai-core/gemini/client.go`

**Current Code:**
```go
func geminiClient(ctx context.Context) (*genai.Client, error) {
	geminiKey := env.GetGeminiAPIKey()
	if geminiKey == "" {
		fmt.Println("GEMINI_API_KEY not set")
		return nil, errors.New("GEMINI_API_KEY not set")
	}
	// ... rest of code
}
```

**Update to:**
```go
package gemini

import (
	"context"
	"errors"
	"fmt"
	"time"
	"sync"

	"github.com/DigitalGRC/GoAIVector/env"
	"github.com/DigitalGRC/GoAIVector/etc/circuitbreaker"
	"github.com/DigitalGRC/GoAIVector/etc/errors"
	"github.com/DigitalGRC/GoAIVector/etc/logtool"
	"github.com/DigitalGRC/GoAIVector/models"
	"google.golang.org/genai"
)

var (
	geminiCircuitBreaker *circuitbreaker.CircuitBreaker
	breakerOnce          sync.Once
)

func initCircuitBreaker() {
	breakerOnce.Do(func() {
		config := circuitbreaker.DefaultConfig()
		geminiCircuitBreaker = circuitbreaker.New(config)
		geminiCircuitBreaker.OnStateChange(func(from, to circuitbreaker.State) {
			logtool.GetLogger().Warnf("Gemini circuit breaker state changed: %s -> %s", from.String(), to.String())
		})
	})
}

func geminiClient(ctx context.Context) (*genai.Client, error) {
	geminiKey := env.GetGeminiAPIKey()
	if geminiKey == "" {
		err := models.NewFractalError(models.ErrCodeAIProviderAuthError, "GEMINI_API_KEY not set")
		logtool.GetLogger().Error(err.Error())
		return nil, err
	}
	
	var httpOpt genai.HTTPOptions
	if baseUrl := env.GetGeminiBaseUrl(); baseUrl != "" {
		t := time.Second * 30 // Increased timeout
		httpOpt = genai.HTTPOptions{BaseURL: baseUrl, Timeout: &t}
	}
	
	client, err := genai.NewClient(ctx, &genai.ClientConfig{
		APIKey:      geminiKey,
		Backend:     genai.BackendGeminiAPI,
		HTTPOptions: httpOpt,
	})
	if err != nil {
		logtool.GetLogger().Errorw("Failed to create Gemini client", "error", err.Error())
		return nil, errors.HandleGeminiError(err)
	}
	return client, nil
}

func GetClient(ctx context.Context) (*genai.Client, error) {
	initCircuitBreaker()
	
	var client *genai.Client
	var err error
	
	breakerErr := geminiCircuitBreaker.Execute(func() error {
		client, err = geminiClient(ctx)
		return err
	})
	
	if breakerErr != nil {
		return nil, models.NewFractalError(models.ErrCodeAIServiceUnavailable, "Circuit breaker is open")
	}
	
	return client, err
}
```

### Step 5: Update Chat Handler with Retry Logic

**File:** `local/services/digrc-ai-core/actions/chat/wrapper.go`

**Update `handleGeminiStream` function:**

```go
func handleGeminiStream(user models.JWTHeader, model, baseUrl, userQuestion string, contents []llms.MessageContent) {
	ctx, cancel := context.WithTimeout(context.Background(), 60*time.Second)
	defer cancel()
	
	opts := []llms.CallOption{}
	responseChunks := ""
	
	opts = append(opts, llms.WithStreamingFunc(func(ctx context.Context, chunk []byte) error {
		responseChunks = fmt.Sprintf("%s%s", responseChunks, string(chunk))
		message := models.IPCMessage{
			Type:      string(models.StreamContent),
			Service:   string(models.ChatService),
			Text:      responseChunks,
			SessionId: user.GetSessionId(),
			UserId:    user.UID,
		}
		return pubsub.PublishOnTopic(models.ChatChunkContent, message)
	}))
	
	apikey := env.GetGeminiAPIKey()
	
	// Send error message on failure
	sendErrorToUser := func(err error) {
		apiErr := errors.HandleGeminiError(err)
		errorMsg := models.IPCMessage{
			Type:      string(models.StreamEOS),
			Service:   string(models.ChatService),
			Text:      apiErr.UserMessage,
			SessionId: user.GetSessionId(),
			UserId:    user.UID,
			Error:     true,
			ErrorCode: int(apiErr.Code),
		}
		pubsub.PublishOnTopic(models.ChatChunkContentEOS, errorMsg)
		logtool.GetLogger().Errorw("Gemini stream error", "error", err, "user", user.UID)
	}
	
	// Use retry logic
	retryConfig := retry.DefaultRetryConfig()
	retryConfig.MaxRetries = 3 // Allow 3 retries for user-facing requests
	
	retryErr := retry.DoWithRetry(ctx, retryConfig, func() error {
		llm, err := getGeminiLLM(ctx, model, apikey, baseUrl)
		if err != nil {
			return errors.HandleGeminiError(err)
		}
		
		resp, err := llm.GenerateContent(ctx, contents, opts...)
		if err != nil {
			return errors.HandleGeminiError(err)
		}
		
		if len(resp.Choices) == 0 {
			return models.NewFractalError(models.ErrCodeAIProviderInternalError, "No response from AI")
		}
		
		// Success - save message
		finalMessage := models.IPCMessage{
			Type:      string(models.StreamEOS),
			Text:      resp.Choices[0].Content,
			Service:   string(models.ChatService),
			SessionId: user.GetSessionId(),
			UserId:    user.UID,
		}
		pubsub.PublishOnTopic(models.ChatChunkContentEOS, finalMessage)
		
		rdb := redisHelper.GetRedis().GetConnection()
		saveMessage(ctx, rdb, models.GetChatHistoryCacheKey(user.GetUserIdStr()), 
			llms.HumanChatMessage{Content: userQuestion}, 24*60)
		saveMessage(ctx, rdb, models.GetChatHistoryCacheKey(user.GetUserIdStr()), 
			llms.AIChatMessage{Content: resp.Choices[0].Content}, 24*60)
		
		return nil
	})
	
	if retryErr != nil {
		sendErrorToUser(retryErr)
	}
}
```

**Add imports:**
```go
import (
	// ... existing imports
	"github.com/DigitalGRC/GoAIVector/etc/retry"
	"github.com/DigitalGRC/GoAIVector/etc/errors"
)
```

### Step 6: Update Chat Actions Handler

**File:** `local/services/digrc-ai-core/actions/chat/actions.go`

**Update `chatHandler` function to handle errors properly:**

```go
func chatHandler(c *fiber.Ctx) error {
	inputForm := c.Locals("inputForm").(models.ChatMessageInput)
	user := middlewares.GetUserHeader[*models.JWTHeader](c)
	
	// Validate input
	if inputForm.Message == "" {
		return etc.Send(c, fiber.StatusBadRequest, nil, 
			models.NewFractalError(models.ErrCodeInvalidInput, "Message cannot be empty"))
	}
	
	rdb := redisHelper.GetRedis().GetConnection()
	
	// Validate Redis connection
	if rdb == nil {
		logtool.GetLogger().Error("Redis connection is nil")
		return etc.Send(c, fiber.StatusServiceUnavailable, nil,
			models.NewFractalError(models.ErrCodeDatabaseConnectionFailed, "Service temporarily unavailable"))
	}
	
	baseUrl := ""
	if os.Getenv("ENV") == "development" {
		baseUrl = env.GetGeminiBaseUrl()
	}
	model := inputForm.Provider.Model
	userQuestion := inputForm.Message
	
	// Load library if specified
	topicInfo := models.ChatTopic{}
	if inputForm.LibId != "" {
		topic, err := chatServices.GetLibByLibId(c.Context(), inputForm.LibId)
		if err != nil {
			logtool.GetLogger().Errorw("Failed to load library", "libId", inputForm.LibId, "error", err)
			return etc.Send(c, fiber.StatusBadRequest, nil, 
				models.NewFractalError(models.ErrCodeNotFound, "Library not found"))
		}
		if topic.Provider.Model != "" {
			inputForm.Provider.Model = topic.Provider.Model
		}
		if topic.Provider.Provider != "" {
			inputForm.Provider.Provider = topic.Provider.Provider
		}
		topicInfo = *topic
	}
	
	// Build messages
	finalMessages := []llms.ChatMessage{}
	if topicInfo.SysPrompt != "" {
		finalMessages = append(finalMessages, llms.SystemChatMessage{Content: topicInfo.SysPrompt})
	}
	
	// Load history with timeout
	ctx, cancel := context.WithTimeout(c.Context(), 5*time.Second)
	history, err := loadHistory(ctx, rdb, models.GetChatHistoryCacheKey(user.GetUserIdStr()))
	cancel()
	
	if err != nil {
		logtool.GetLogger().Errorw("Failed to load chat history", "error", err, "userId", user.UID)
		// Continue without history rather than failing completely
		history = []llms.ChatMessage{}
	}
	finalMessages = append(finalMessages, history...)
	
	// Load retrieval context if available
	if topicInfo.Retriever != nil {
		ctx, cancel := context.WithTimeout(c.Context(), 10*time.Second)
		docs, err := LoadNativeRetrieverByTopic(ctx, *topicInfo.Retriever, userQuestion)
		cancel()
		
		if err != nil {
			logtool.GetLogger().Errorw("Failed to load retrieval context", "error", err)
			// Continue without retrieval context
			docs = []schema.Document{}
		}
		
		if len(docs) > 0 {
			retrievalMsg := llms.SystemChatMessage{
				Content: fmt.Sprintf(`%s %s`, topicInfo.Retriever.Intro, joinDocs(docs)),
			}
			finalMessages = append(finalMessages, retrievalMsg)
		}
	}
	
	finalMessages = append(finalMessages, llms.HumanChatMessage{Content: userQuestion})
	
	// Convert to MessageContent format
	content := []llms.MessageContent{}
	for _, msg := range finalMessages {
		switch m := msg.(type) {
		case llms.HumanChatMessage:
			content = append(content, llms.TextParts(llms.ChatMessageTypeHuman, m.Content))
		case llms.AIChatMessage:
			content = append(content, llms.TextParts(llms.ChatMessageTypeAI, m.Content))
		case llms.SystemChatMessage:
			content = append(content, llms.TextParts(llms.ChatMessageTypeSystem, m.Content))
		}
	}
	
	// Handle different providers
	switch inputForm.Provider.Provider {
	case models.ProviderGemini:
		go handleGeminiStream(*user, model, baseUrl, userQuestion, content)
		return etc.Send(c, fiber.StatusOK, "Processing request. Please listen to socket...", nil)
	default:
		return etc.Send(c, fiber.StatusBadRequest, nil, 
			models.NewFractalError(models.ErrCodeInvalidInput, "Unsupported provider"))
	}
}
```

**Add import:**
```go
import "time"
```

### Step 7: Update ZeroShotContent with Error Handling

**File:** `local/services/digrc-ai-core/actions/chat/wrapper.go`

```go
func ZeroShotContent(ctx context.Context, textMessage, model string, client *genai.Client) ([]string, error) {
	if client == nil {
		return nil, models.NewFractalError(models.ErrCodeAIProviderAuthError, "Gemini client not initialized")
	}
	
	if textMessage == "" {
		return nil, models.NewFractalError(models.ErrCodeInvalidInput, "Text message cannot be empty")
	}
	
	// Add timeout
	ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
	defer cancel()
	
	result, err := client.Models.GenerateContent(
		ctx,
		model,
		genai.Text(textMessage),
		nil,
	)
	
	if err != nil {
		return nil, errors.HandleGeminiError(err)
	}
	
	if result == nil || len(result.Candidates) == 0 {
		return nil, models.NewFractalError(models.ErrCodeAIProviderInternalError, "No response from AI")
	}
	
	finalResult := make([]string, 0)
	for _, candid := range result.Candidates {
		for _, part := range candid.Content.Parts {
			if part.Text != "" {
				finalResult = append(finalResult, part.Text)
			}
		}
	}
	
	if len(finalResult) == 0 {
		return nil, models.NewFractalError(models.ErrCodeAIProviderInternalError, "Empty response from AI")
	}
	
	return finalResult, nil
}
```

### Step 8: Add Global Error Handler Middleware

**File:** `local/services/digrc-ai-core/app.go`

**Add after middleware setup:**
```go
import (
	// ... existing imports
	"github.com/DigitalGRC/GoAIVector/etc/errors"
	"github.com/DigitalGRC/GoAIVector/models"
)

// Add error handler middleware
app.Use(func(c *fiber.Ctx) error {
	err := c.Next()
	
	// Handle errors
	if err != nil {
		code := fiber.StatusInternalServerError
		var apiErr *models.ApiError
		
		if e, ok := err.(*models.ApiError); ok {
			apiErr = e
			code = e.HTTPStatus
		} else if e, ok := err.(*fiber.Error); ok {
			code = e.Code
			apiErr = models.NewFractalError(models.ErrCodeInternalError, e.Message)
		} else {
			apiErr = models.NewFractalError(models.ErrCodeInternalError, err.Error())
		}
		
		return c.Status(code).JSON(errors.SendErrorResponse(apiErr))
	}
	
	return nil
})
```

### Step 9: Update Vector Search Error Handling

**File:** `local/services/digrc-ai-core/actions/chat/wrapper.go`

```go
func LoadNativeRetrieverByTopic(ctx context.Context, retriever models.TopicRetriever, userQuestion string) ([]schema.Document, error) {
	if retriever.CollectionInfo == nil {
		return nil, models.NewFractalError(models.ErrCodeInvalidInput, "Collection info is required")
	}
	
	topk := 3
	if retriever.TopK > 0 {
		topk = retriever.TopK
	}
	
	// Add timeout
	ctx, cancel := context.WithTimeout(ctx, 10*time.Second)
	defer cancel()
	
	embedInfo := fmt.Sprintf(`%s  %s`, retriever.Supplement, userQuestion)
	score := float32(0.7)
	req := models.VectorSearchRequest{
		Query:          embedInfo,
		Limit:          topk,
		ScoreThreshold: &score,
		Filter:         retriever.Tags,
	}
	
	vectorService := vector.NewVectorService()
	response, err := vectorService.SearchVectorsOnCollection(ctx, retriever.CollectionInfo, req)
	if err != nil {
		logtool.GetLogger().Errorw("Failed to search vectors", "error", err, "collection", retriever.Collection)
		
		// Return empty results rather than failing completely
		if errors.Is(err, context.DeadlineExceeded) {
			return []schema.Document{}, nil
		}
		return nil, models.NewFractalError(models.ErrCodeDatabaseQueryTimeout, "Vector search timed out")
	}
	
	return response, nil
}
```

### Step 10: Testing Checklist

- [ ] Test with rate limit errors (429) - should retry and show user-friendly message
- [ ] Test with service unavailable (503) - should retry with backoff
- [ ] Test with timeout - should respect timeout and return error
- [ ] Test circuit breaker - should open after failures
- [ ] Test Redis connection failure - should handle gracefully
- [ ] Test invalid API key - should return auth error
- [ ] Test empty response from AI - should handle gracefully
- [ ] Test concurrent requests - should handle load properly

### Step 11: Monitoring

Add logging for:
- All error occurrences with context
- Circuit breaker state changes
- Retry attempts and outcomes
- Request latencies
- Error rates by type

### Step 12: Configuration

**Add to environment variables:**
```
GEMINI_TIMEOUT_SECONDS=30
GEMINI_MAX_RETRIES=3
CIRCUIT_BREAKER_FAILURE_THRESHOLD=5
CIRCUIT_BREAKER_TIMEOUT_SECONDS=60
```

## Summary

This implementation provides:
1. ✅ Comprehensive error codes and types
2. ✅ Retry logic with exponential backoff
3. ✅ Circuit breaker pattern
4. ✅ User-friendly error messages
5. ✅ Graceful degradation
6. ✅ Timeout handling
7. ✅ Proper logging

**Next Steps:**
- Implement changes step by step
- Test each component
- Monitor error rates in production
- Adjust retry/timeout values based on real-world usage

