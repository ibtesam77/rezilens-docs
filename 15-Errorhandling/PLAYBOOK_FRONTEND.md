# Frontend Services - Error Handling Implementation Playbook

## Overview
This playbook covers error handling implementation for both Admin Panel and User Panel (Vue.js applications).

## Implementation Steps

### Step 1: Create Error Handling Composable

**File:** `local/services/digrc-admin-panel/src/composables/useErrorHandler.js`

```javascript
import { ref } from 'vue'
import { useI18n } from 'vue-i18n' // if using i18n

export function useErrorHandler() {
  const errors = ref([])
  const { t } = useI18n?.() || { t: (key) => key }

  const handleError = (error, context = {}) => {
    console.error('Error occurred:', error, context)
    
    let errorMessage = 'An unexpected error occurred. Please try again.'
    let errorCode = null
    let retryable = false
    let retryAfter = null
    
    // Handle different error types
    if (error.response) {
      // API error response
      const errorData = error.response.data?.error || {}
      errorCode = errorData.code
      errorMessage = errorData.userMessage || errorData.message || errorMessage
      retryable = errorData.retryable || false
      retryAfter = errorData.retryAfter || null
      
      // Handle specific status codes
      switch (error.response.status) {
        case 400:
          errorMessage = errorData.userMessage || 'Invalid input. Please check your request.'
          break
        case 401:
          errorMessage = 'Your session has expired. Please log in again.'
          // Redirect to login
          setTimeout(() => {
            window.location.href = '/login'
          }, 2000)
          break
        case 403:
          errorMessage = "You don't have permission to perform this action."
          break
        case 404:
          errorMessage = 'The requested resource was not found.'
          break
        case 429:
          errorMessage = 'Too many requests. Please try again in a moment.'
          break
        case 503:
          errorMessage = 'Service is temporarily unavailable. Please try again in a moment.'
          break
        case 504:
          errorMessage = 'Request timed out. Please try again.'
          break
      }
    } else if (error.request) {
      // Network error
      errorMessage = 'Network connection issue. Please check your connection and try again.'
    } else if (error.message) {
      // Other error
      errorMessage = error.message
    }
    
    return {
      message: errorMessage,
      code: errorCode,
      retryable,
      retryAfter,
      originalError: error,
    }
  }

  const showError = (error, options = {}) => {
    const errorInfo = handleError(error)
    
    // You can integrate with your notification system here
    // For example, using a toast library
    if (window.$toast || options.showToast !== false) {
      const toast = window.$toast || (window.$nuxt?.$toast) || null
      if (toast) {
        toast.error(errorInfo.message, {
          duration: errorInfo.retryable ? 5000 : 3000,
          position: 'top-right',
        })
      }
    }
    
    // Add to errors array for component access
    errors.value.push({
      ...errorInfo,
      timestamp: new Date(),
      id: Date.now(),
    })
    
    return errorInfo
  }

  const clearErrors = () => {
    errors.value = []
  }

  const retryRequest = async (requestFn, maxRetries = 3, delay = 1000) => {
    for (let attempt = 0; attempt < maxRetries; attempt++) {
      try {
        return await requestFn()
      } catch (error) {
        const errorInfo = handleError(error)
        
        if (!errorInfo.retryable || attempt === maxRetries - 1) {
          throw error
        }
        
        // Wait before retry with exponential backoff
        const waitTime = delay * Math.pow(2, attempt)
        await new Promise(resolve => setTimeout(resolve, waitTime))
      }
    }
  }

  return {
    errors,
    handleError,
    showError,
    clearErrors,
    retryRequest,
  }
}
```

### Step 2: Create API Interceptor for Error Handling

**File:** `local/services/digrc-admin-panel/src/composables/my-fetch.js`

**Update to include error handling:**

```javascript
import { ref } from 'vue'
import { useErrorHandler } from './useErrorHandler'

export default function useMyFetch(baseUrl, endpoint, options = {}) {
  const data = ref(null)
  const error = ref(null)
  const loading = ref(false)
  const { handleError, showError } = useErrorHandler()

  const execute = async (method = 'GET', body = null, customOptions = {}) => {
    loading.value = true
    error.value = null

    try {
      const url = `${baseUrl}/${endpoint}`
      const config = {
        method,
        headers: {
          'Content-Type': 'application/json',
          ...options.headers,
          ...customOptions.headers,
        },
        ...options,
        ...customOptions,
      }

      // Add auth token if available
      const token = localStorage.getItem('token') || sessionStorage.getItem('token')
      if (token) {
        config.headers['Authorization'] = `Bearer ${token}`
      }

      if (body && (method === 'POST' || method === 'PUT' || method === 'PATCH')) {
        config.body = JSON.stringify(body)
      }

      const response = await fetch(url, config)
      
      // Handle non-JSON responses
      const contentType = response.headers.get('content-type')
      const isJson = contentType && contentType.includes('application/json')
      
      let responseData
      if (isJson) {
        responseData = await response.json()
      } else {
        responseData = await response.text()
      }

      // Check if response indicates an error
      if (!response.ok) {
        const errorInfo = {
          response: {
            status: response.status,
            statusText: response.statusText,
            data: responseData,
          },
          message: responseData?.error?.userMessage || responseData?.error?.message || 'Request failed',
        }
        
        // Handle specific error codes
        if (response.status === 401) {
          // Clear auth and redirect
          localStorage.removeItem('token')
          sessionStorage.removeItem('token')
          if (window.location.pathname !== '/login') {
            window.location.href = '/login?redirect=' + encodeURIComponent(window.location.pathname)
          }
        }
        
        throw errorInfo
      }

      data.value = responseData
      return responseData
    } catch (err) {
      error.value = handleError(err)
      
      // Auto-show error unless disabled
      if (options.showError !== false) {
        showError(err)
      }
      
      throw err
    } finally {
      loading.value = false
    }
  }

  // Convenience methods
  const get = (customOptions = {}) => execute('GET', null, customOptions)
  const post = (body = null, customOptions = {}) => execute('POST', body, customOptions)
  const put = (body = null, customOptions = {}) => execute('PUT', body, customOptions)
  const patch = (body = null, customOptions = {}) => execute('PATCH', body, customOptions)
  const del = (customOptions = {}) => execute('DELETE', null, customOptions)
  
  const json = () => ({
    get: (customOptions = {}) => get(customOptions),
    post: (body, customOptions = {}) => post(body, customOptions),
    put: (body, customOptions = {}) => put(body, customOptions),
    patch: (body, customOptions = {}) => patch(body, customOptions),
    delete: (customOptions = {}) => del(customOptions),
  })

  return {
    data,
    error,
    loading,
    execute,
    get,
    post,
    put,
    patch,
    delete: del,
    json,
  }
}
```

### Step 3: Create Error Boundary Component

**File:** `local/services/digrc-admin-panel/src/components/ErrorBoundary.vue`

```vue
<template>
  <div v-if="hasError" class="error-boundary">
    <div class="error-content">
      <h2>{{ errorTitle }}</h2>
      <p>{{ errorMessage }}</p>
      <div class="error-actions">
        <button @click="retry" v-if="retryable" class="btn btn-primary">
          Try Again
        </button>
        <button @click="goHome" class="btn btn-secondary">
          Go Home
        </button>
      </div>
      <details v-if="showDetails" class="error-details">
        <summary>Technical Details</summary>
        <pre>{{ errorDetails }}</pre>
      </details>
    </div>
  </div>
  <slot v-else />
</template>

<script setup>
import { ref, onErrorCaptured, provide } from 'vue'

const props = defineProps({
  fallback: {
    type: String,
    default: 'Something went wrong',
  },
  showDetails: {
    type: Boolean,
    default: process.env.NODE_ENV === 'development',
  },
})

const hasError = ref(false)
const errorTitle = ref('An Error Occurred')
const errorMessage = ref(props.fallback)
const errorDetails = ref('')
const retryable = ref(false)

const retry = () => {
  hasError.value = false
  errorDetails.value = ''
  window.location.reload()
}

const goHome = () => {
  window.location.href = '/'
}

onErrorCaptured((err, instance, info) => {
  hasError.value = true
  errorMessage.value = err.message || props.fallback
  errorDetails.value = `${err.toString()}\n\nComponent: ${info}\n\nStack: ${err.stack}`
  
  // Check if error is retryable
  if (err.response?.data?.error?.retryable) {
    retryable.value = true
  }
  
  console.error('Error captured by boundary:', err, info)
  
  return false // Prevent error from propagating
})

// Provide error handler to children
provide('errorHandler', {
  setError: (error) => {
    hasError.value = true
    errorMessage.value = error.message || props.fallback
    errorDetails.value = error.stack || error.toString()
  },
  clearError: () => {
    hasError.value = false
  },
})
</script>

<style scoped>
.error-boundary {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 400px;
  padding: 2rem;
}

.error-content {
  text-align: center;
  max-width: 600px;
}

.error-content h2 {
  color: #dc3545;
  margin-bottom: 1rem;
}

.error-actions {
  margin-top: 2rem;
  display: flex;
  gap: 1rem;
  justify-content: center;
}

.error-details {
  margin-top: 2rem;
  text-align: left;
}

.error-details pre {
  background: #f5f5f5;
  padding: 1rem;
  border-radius: 4px;
  overflow-x: auto;
  font-size: 0.875rem;
}
</style>
```

### Step 4: Create Retry Button Component

**File:** `local/services/digrc-admin-panel/src/components/RetryButton.vue`

```vue
<template>
  <button 
    @click="handleRetry" 
    :disabled="loading || (retryAfter && retryAfter > 0)"
    class="retry-button"
  >
    <span v-if="loading">Retrying...</span>
    <span v-else-if="retryAfter && retryAfter > 0">
      Retry in {{ retryAfter }}s
    </span>
    <span v-else>Retry</span>
  </button>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const props = defineProps({
  retryAfter: {
    type: Number,
    default: null,
  },
  onRetry: {
    type: Function,
    required: true,
  },
})

const loading = ref(false)
const countdown = ref(props.retryAfter)

let countdownInterval = null

onMounted(() => {
  if (countdown.value && countdown.value > 0) {
    countdownInterval = setInterval(() => {
      countdown.value--
      if (countdown.value <= 0) {
        clearInterval(countdownInterval)
      }
    }, 1000)
  }
})

onUnmounted(() => {
  if (countdownInterval) {
    clearInterval(countdownInterval)
  }
})

const handleRetry = async () => {
  if (loading.value) return
  
  loading.value = true
  try {
    await props.onRetry()
  } finally {
    loading.value = false
  }
}
</script>

<style scoped>
.retry-button {
  padding: 0.5rem 1rem;
  border: 1px solid #007bff;
  background: #007bff;
  color: white;
  border-radius: 4px;
  cursor: pointer;
}

.retry-button:disabled {
  opacity: 0.6;
  cursor: not-allowed;
}

.retry-button:hover:not(:disabled) {
  background: #0056b3;
}
</style>
```

### Step 5: Update API Service Calls

**File:** `local/services/digrc-admin-panel/src/services/API.js`

**Wrap API calls with error handling:**

```javascript
import { useErrorHandler } from '@/composables/useErrorHandler'

// Example update for a method
async function updateWithErrorHandling(apiCall, errorContext = '') {
  const { showError, retryRequest } = useErrorHandler()
  
  try {
    return await retryRequest(async () => {
      return await apiCall()
    }, 3, 1000) // max 3 retries, 1s initial delay
  } catch (error) {
    showError(error, { context: errorContext })
    throw error
  }
}

// Update existing methods to use error handling
export default {
  // ... existing code
  
  async updateMemberRequest(payload) {
    return updateWithErrorHandling(
      () => useMyFetch(baseUrl, "admin/user/profile/edit").json().post(payload),
      'Update member'
    )
  },
  
  // ... rest of methods
}
```

### Step 6: Add Loading and Error States to Components

**Example component update:**

```vue
<template>
  <div>
    <ErrorBoundary>
      <div v-if="loading" class="loading">
        Loading...
      </div>
      
      <div v-else-if="error" class="error-state">
        <p>{{ error.message }}</p>
        <RetryButton 
          v-if="error.retryable"
          :retry-after="error.retryAfter"
          :on-retry="fetchData"
        />
      </div>
      
      <div v-else>
        <!-- Your content -->
      </div>
    </ErrorBoundary>
  </div>
</template>

<script setup>
import { ref, onMounted } from 'vue'
import { useErrorHandler } from '@/composables/useErrorHandler'
import ErrorBoundary from '@/components/ErrorBoundary.vue'
import RetryButton from '@/components/RetryButton.vue'
import API from '@/services/API'

const { handleError, showError } = useErrorHandler()
const loading = ref(false)
const error = ref(null)
const data = ref(null)

const fetchData = async () => {
  loading.value = true
  error.value = null
  
  try {
    data.value = await API.someMethod()
  } catch (err) {
    error.value = handleError(err)
  } finally {
    loading.value = false
  }
}

onMounted(() => {
  fetchData()
})
</script>
```

### Step 7: Handle Socket/WebSocket Errors

**For AI chat or real-time features:**

```javascript
// In your socket connection handler
socket.on('error', (error) => {
  const { showError } = useErrorHandler()
  showError({
    message: error.message || 'Connection error occurred',
    retryable: true,
  })
})

socket.on('disconnect', (reason) => {
  if (reason === 'io server disconnect') {
    // Server disconnected, try to reconnect
    socket.connect()
  } else {
    // Client disconnected
    const { showError } = useErrorHandler()
    showError({
      message: 'Connection lost. Attempting to reconnect...',
      retryable: true,
    })
  }
})

socket.on('reconnect', () => {
  // Show success message
  if (window.$toast) {
    window.$toast.success('Reconnected successfully')
  }
})
```

### Step 8: Testing Checklist

- [ ] Test 400 errors - should show validation message
- [ ] Test 401 errors - should redirect to login
- [ ] Test 403 errors - should show permission message
- [ ] Test 429 errors - should show retry button with countdown
- [ ] Test 503 errors - should show retry button
- [ ] Test network errors - should show connection message
- [ ] Test timeout errors - should show timeout message
- [ ] Test retry functionality
- [ ] Test error boundary catches component errors
- [ ] Test error messages are user-friendly

### Step 9: Add Error Tracking (Optional)

**Integrate with error tracking service (e.g., Sentry):**

```javascript
// In useErrorHandler.js
import * as Sentry from '@sentry/vue' // if using Sentry

const handleError = (error, context = {}) => {
  // ... existing code ...
  
  // Send to error tracking service
  if (window.Sentry || Sentry) {
    Sentry.captureException(error, {
      tags: {
        errorCode: errorCode,
        retryable: retryable,
      },
      extra: context,
    })
  }
  
  // ... rest of code
}
```

## Summary

This implementation provides:
1. ✅ Centralized error handling composable
2. ✅ API interceptor for automatic error handling
3. ✅ Error boundary component
4. ✅ Retry functionality with exponential backoff
5. ✅ User-friendly error messages
6. ✅ Retry button with countdown
7. ✅ Network error handling
8. ✅ Authentication error handling
9. ✅ Loading and error states
10. ✅ Error tracking integration

**Next Steps:**
1. Copy composables to both admin and user panels
2. Update API service files
3. Add ErrorBoundary to main layout
4. Update components to use error handling
5. Test all error scenarios
6. Configure error tracking service

**Note:** Repeat these steps for `digrc-user-panel` with the same structure.

