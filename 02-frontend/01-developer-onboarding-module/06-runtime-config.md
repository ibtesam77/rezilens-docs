# Runtime Configuration Guide

This document explains how to use the runtime configuration system for DiGRC, which allows you to deploy the same Docker image across different environments without rebuilding.

## Overview

The application now supports **runtime configuration** instead of build-time configuration. This means:
- **Build once, deploy anywhere**: Same Docker image works in dev, staging, and production
- **No rebuilds required**: Change configuration by setting environment variables
- **Faster deployments**: No need to rebuild when URLs change
- **Unified variable names**: Same `VITE_*` prefix for both development and production

## How It Works

1. **`public/config.js`**: Template file containing default configuration
2. **`src/config/runtime-config.js`**: Utility to read configuration with fallbacks
3. **`docker-entrypoint.sh`**: Generates `config.js` from environment variables at container startup
4. **`index.html`**: Loads `/config.js` before the application starts

## Configuration Values

The following environment variables are supported (all use `VITE_` prefix):

| Variable | Description |
|----------|-------------|
| `VITE_BASE_URL` | Main API endpoint |
| `VITE_ASSET_URL` | Asset service URL |
| `VITE_CHAT_URL` | Chat service URL |
| `VITE_SOCKET_URL` | WebSocket URL |
| `VITE_ADMIN_PANEL_URL` | Admin panel URL |
| `VITE_USER_PANEL_URL` | User panel URL |
| `VITE_COOKIE_DOMAIN` | Cookie domain |

**Note:** The `VITE_` prefix is used in both development and production for consistency.

## Usage

### Local Development

**Setting up your local environment:**

1. **Get configuration from the config service repository:**
   - Navigate to: `https://github.com/DigitalGRC/rezilens-config-service`
   - Open: `digrc/local/envfiles/local-config.env`
   - Locate the `shared-config` section

2. **Create `.env` file in your project root:**
   - Copy the environment variables from the `shared-config` section
   - Paste them into a new `.env` file in the DiGRC project root
   - All variables should have the `VITE_` prefix

3. **Run development server:**
```bash
npm install
npm run dev
```

The application will automatically load configuration from the `.env` file during development.

### Docker Deployment

#### Option 1: Environment Variables in docker run

```bash
docker run -d \
  -p 80:80 \
  -e VITE_BASE_URL=<your-api-url> \
  -e VITE_ASSET_URL=<your-asset-url> \
  -e VITE_CHAT_URL=<your-chat-url> \
  -e VITE_SOCKET_URL=<your-socket-url> \
  -e VITE_ADMIN_PANEL_URL=<your-admin-url> \
  -e VITE_USER_PANEL_URL=<your-user-url> \
  -e VITE_COOKIE_DOMAIN=<your-cookie-domain> \
  your-image:latest
```

#### Option 2: Docker Compose with .env file (Recommended)

**1. Ensure your docker-compose.yml passes environment variables:**

```yaml
version: '3.8'
services:
  digrc:
    image: your-image:latest
    ports:
      - "80:80"
    environment:
      - VITE_BASE_URL=${VITE_BASE_URL}
      - VITE_ASSET_URL=${VITE_ASSET_URL}
      - VITE_CHAT_URL=${VITE_CHAT_URL}
      - VITE_SOCKET_URL=${VITE_SOCKET_URL}
      - VITE_ADMIN_PANEL_URL=${VITE_ADMIN_PANEL_URL}
      - VITE_USER_PANEL_URL=${VITE_USER_PANEL_URL}
      - VITE_COOKIE_DOMAIN=${VITE_COOKIE_DOMAIN}
```

**2. Get configuration from rezilens-config-service:**
   - Navigate to: `https://github.com/DigitalGRC/rezilens-config-service`
   - Find the appropriate environment config file (draft, staging, production, etc.)
   - Copy the `shared-config` section variables

**3. Create environment-specific .env file:**
   - Create `.env` file in your docker-compose directory
   - Paste the configuration variables from rezilens-config-service
   - Ensure all variables have the `VITE_` prefix

**4. Deploy:**
```bash
# Deploy with the .env file
docker-compose up -d

# Or specify a different env file
docker-compose --env-file .env.production up -d
```

**Benefits:**
- ✅ Configuration managed centrally in rezilens-config-service
- ✅ Same variable names for all environments
- ✅ No hardcoded URLs in code or documentation

#### Option 3: Kubernetes ConfigMap

**1. Get configuration from rezilens-config-service** for your environment (draft, staging, production)

**2. Create ConfigMap:**
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: digrc-config
data:
  VITE_BASE_URL: "<from-rezilens-config-service>"
  VITE_ASSET_URL: "<from-rezilens-config-service>"
  VITE_CHAT_URL: "<from-rezilens-config-service>"
  VITE_SOCKET_URL: "<from-rezilens-config-service>"
  VITE_ADMIN_PANEL_URL: "<from-rezilens-config-service>"
  VITE_USER_PANEL_URL: "<from-rezilens-config-service>"
  VITE_COOKIE_DOMAIN: "<from-rezilens-config-service>"
```

**3. Create Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: digrc
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: digrc
        image: your-image:latest
        envFrom:
        - configMapRef:
            name: digrc-config
```

## Building the Docker Image

Build the image **once** without environment-specific variables:

```bash
# Build the image (works for all environments)
docker build -t digrc:latest .
```

The same image can now be deployed to any environment by changing the environment variables at runtime.

## Verifying Configuration

After starting the container, you can verify the configuration was generated correctly:

```bash
# Check container logs for generated config
docker logs <container-id>
# You should see: "Generating runtime configuration from environment variables..."

# Check the generated config.js
docker exec -it <container-id> cat /usr/share/nginx/html/config.js
```

Or check in the browser console:
```javascript
console.log(window.APP_CONFIG)
```

You should see all your configuration values populated with the correct URLs from your environment variables.

## Migration from Old System

### Before (Build-time configuration):
- Had to rebuild Docker image for each environment
- Used different `.env` files during build
- Required multiple CI/CD pipelines or build steps
- Different variable names for dev vs production

### After (Runtime configuration):
- Build once, deploy to all environments
- Pass environment variables at container startup
- Single CI/CD pipeline, multiple deployment configs
- **Unified `VITE_*` prefix for all environments**

### What Changed:
1. **`src/constants/config.js`**: Now imports from `runtime-config.js` instead of `import.meta.env`
2. **`index.html`**: Loads `/config.js` before application starts
3. **`Dockerfile`**: Uses entrypoint script to generate config at startup
4. **`docker-entrypoint.sh`**: Uses `VITE_*` prefix for consistency with development
5. **Deployment**: Environment variables passed at runtime instead of build time

## Fallback Behavior

The configuration system has multiple fallback layers:

1. **Runtime config** (`window.APP_CONFIG` from `/config.js`) - **Production**
2. **Build-time env vars** (`import.meta.env.VITE_*` from `.env` files) - **Development**
3. **Hardcoded defaults** (as last resort)

This ensures the app works even if configuration is missing.

## Adding New Configuration Values

To add a new runtime configuration value:

1. **Update `docker-entrypoint.sh`:**
```bash
  NEW_API_URL: '${VITE_NEW_API_URL}',
```

2. **Update `public/config.js`:**
```javascript
  NEW_API_URL: '',
```

3. **Update `src/config/runtime-config.js`:**
```javascript
newApiUrl: runtimeConfig.NEW_API_URL || import.meta.env.VITE_NEW_API_URL,
```

4. **Use in your app:**
```javascript
import { getRuntimeConfig } from '@/config/runtime-config'
const { newApiUrl } = getRuntimeConfig()
```

## Troubleshooting

### App shows incorrect URLs or hardcoded values
**Symptoms:** App loads with hardcoded development URLs instead of production values

**Solution:**
- Check environment variables are set correctly: `docker inspect <container-id>`
- Verify `config.js` was generated: `docker exec <container> cat /usr/share/nginx/html/config.js`
- Check browser console: `console.log(window.APP_CONFIG)`
- Ensure variables use `VITE_` prefix
- **Most common issue:** Environment variables not passed to container - check your docker-compose.yml `environment:` section

### Cookie errors: "Cookie has been rejected for invalid domain"
**Symptoms:** Cookies not being set, authentication fails

**Common causes:**
- `VITE_COOKIE_DOMAIN` doesn't match your deployment domain
- Using invalid TLD like `.draft` (browsers reject non-standard TLDs)
- Domain mismatch between app URL and cookie domain

**Solutions:**
- For production: Use `.yourdomain.com` (e.g., `.digrc.com`)
- For local/custom domains: Use the specific hostname without the leading dot (e.g., `front-digrc.draft` instead of `.draft`)
- For localhost: Use `localhost`
- Check browser DevTools → Application → Cookies to see rejection reason

### Config.js not loading
- Ensure `/config.js` is accessible (check nginx configuration)
- Verify entrypoint script has execute permissions: `ls -l /docker-entrypoint.sh`
- Check Docker logs: `docker logs <container-id>`
- Look for "Generating runtime configuration from environment variables..." message

### Build fails
- Ensure `docker-entrypoint.sh` exists and has correct line endings (LF, not CRLF)
- Verify `public/config.js` exists (used as fallback during development)
- Check script has execute permissions in Dockerfile: `RUN chmod +x /docker-entrypoint.sh`

### Variables not being substituted
- Ensure you're passing environment variables to the container (not just to `docker build`)
- Use `docker run -e VITE_BASE_URL=...` or docker-compose `environment:` section
- Check variable names match exactly (case-sensitive, including `VITE_` prefix)
- Verify docker-compose.yml has the `environment:` section with all `VITE_*` variables

## Best Practices

1. **Use rezilens-config-service as single source of truth**: Always get configuration values from the centralized config repository
2. **Use .env files for docker-compose**: Keep environment-specific configs in separate files
3. **Never commit sensitive values**: Use secrets management for passwords/tokens. Never commit `.env` files with secrets
4. **Test in staging first**: Verify configuration before deploying to production
5. **Use the same variable names**: Keep `VITE_` prefix everywhere for consistency
6. **Verify after deployment**: Always check `docker logs` and `window.APP_CONFIG` after deployment
7. **Cookie domain must match**: Ensure `VITE_COOKIE_DOMAIN` matches your actual deployment domain

## Benefits

1. **Deployment Speed**: No rebuild required for configuration changes
2. **CI/CD Efficiency**: One build artifact, multiple deployments
3. **Cost Savings**: Fewer builds = less CI/CD time and resources
4. **Consistency**: Same image tested in staging deployed to production
5. **Flexibility**: Easy to add new environments or update URLs
6. **Debugging**: Can change configuration without code changes
7. **Developer Experience**: Same variable names in dev and prod - no confusion!

## Example Workflow

### Building and Deploying to Multiple Environments

```bash
# 1. Build once
docker build -t digrc:1.0.0 .

# 2. Tag for different registries
docker tag digrc:1.0.0 registry.example.com/digrc:1.0.0

# 3. Push
docker push registry.example.com/digrc:1.0.0

# 4. Deploy to staging
docker-compose --env-file .env.staging up -d

# 5. Test in staging
# ... run tests ...

# 6. Deploy to production (same image!)
docker-compose --env-file .env.production up -d
```

## Notes

- The `public/config.js` file is used during development and as a template
- In Docker, `docker-entrypoint.sh` generates the final `config.js` at container startup
- Old `.env` files still work for local development
- The `VITE_` prefix is recognized by Vite during development and stripped in production
- No code changes needed in the app - it automatically reads from both sources
