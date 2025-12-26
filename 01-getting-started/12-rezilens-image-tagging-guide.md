# Docker Hub Image Tagging Strategy - Complete Guide

## Overview

This document provides a comprehensive tagging strategy for Docker images . Use this as a reference to ensure consistency, discoverability, and proper version management.

---

## 1. Version Tags (Required)

### Semantic Versioning

- `latest` - Most recent stable release (default)
- `1.2.3` - Full semantic version (MAJOR.MINOR.PATCH)
- - `1.2` - Minor version (auto-updates to latest patch)
- `1` - Major version (auto-updates to latest minor/patch)

### Pre-release Versions

- `1.2.3-alpha` - Alpha release
- `1.2.3-beta` - Beta release

---

## 2. Environment Tags

- `draft` - Draft environment 
- `develop` - Development environment
- `staging` - Staging environment
- `prod`  - Production environment
- `stable` - Current stable production version
- `unstable` - Experimental/unstable builds

---

## 3. Architecture/Platform Tags

### CPU Architectures

- `amd64` - Intel/AMD 64-bit
- `arm64`  - ARM 64-bit (Apple Silicon, AWS Graviton)
- `armv7` - ARM 32-bit v7
- `armv6` - ARM 32-bit v6 (older Raspberry Pi)
- `386` or `i386` - 32-bit Intel/AMD
- `ppc64le` - IBM POWER8+ (little-endian)
- `s390x` - IBM Z mainframe

### Combined Version + Architecture

- `1.2.3-amd64`
- `1.2.3-arm64`
- `1.2.3-armv7`

---

## 4. Base Image/OS Tags

### Linux Distributions

- `alpine` - Alpine Linux (minimal, 5-10MB)
- `debian` - Debian-based
- `ubuntu` - Ubuntu-based
- `centos` - CentOS-based
- `fedora` - Fedora-based
- `slim` - Minimal Debian variant
- `scratch` - From scratch (no base OS)

### Combined Tags

- `1.2.3-alpine`
- `1.2.3-alpine3.19`
- `1.2.3-alpine-arm64`
- `1.2.3-debian-slim`
- `1.2.3-ubuntu-jammy`

---

## 5. Runtime/Language Version Tags

For language-specific images:

- `python3.11` - Python version
- `node20` - Node.js version
- `java17` - Java version
- `go1.21` - Go version
- `ruby3.2` - Ruby version
- `1.2.3-python3.11-alpine`

---

## 6. Build Metadata Tags


### Date/Timestamp Tags

- `2025-10-09` - ISO date format (YYYY-MM-DD)

---

## 7. Feature/Variant Tags


### Tool-specific Variants

- `nginx` - Includes Nginx
- `apache` - Includes Apache
- `fpm` - PHP-FPM variant
- `cli` - Command-line only version

---

## Complete Tagging Examples

### Example 1: Simple Web Application

```
myapp:latest
myapp:1.2.3
myapp:1.2
myapp:1
myapp:1.2.3-alpine
myapp:1.2.3-debian
myapp:stable
myapp:dev
```

### Example 2: Multi-Architecture Python App

```
myapp:1.2.3                    # Multi-arch manifest
myapp:1.2.3-python3.11
myapp:1.2.3-python3.11-alpine
myapp:1.2.3-alpine-arm64
myapp:1.2.3-alpine-amd64
myapp:git-a1b2c3d
myapp:2025-10-09
```

### Example 3: Complex Enterprise Application

```
myapp:2.5.1
myapp:2.5
myapp:2
myapp:latest
myapp:stable
myapp:2.5.1-alpine3.19-amd64
myapp:2.5.1-ubuntu-jammy-arm64
myapp:2.5.1-node20-alpine
myapp:2.5.1-distroless
myapp:prod
myapp:staging
myapp:build-1234
myapp:git-abc123def
myapp:2025-10-09-1430
myapp:[commitid]
```

---

## Best Practices

### Do's

1. **Always use semantic versioning** for releases
2. **Create multi-arch manifests** instead of separate architecture tags when possible
3. **Tag the same image multiple times** (e.g., `1.2.3`, `1.2`, `1`, `latest`)
4. **Use consistent naming conventions** across your organization
5. **Document your tagging strategy** in repository README
6. **Automate tagging** in CI/CD pipelines
7. **Include metadata tags** for traceability (git SHA, build number)

### Don'ts

1. **Don't overwrite tags** (except `latest`, `dev`, environment tags)
2. **Don't use `latest` in production** - always pin to specific versions
3. **Don't create too many redundant tags** - keep it manageable
4. **Don't use dates as version numbers** - use them as metadata
5. **Don't mix tagging strategies** - be consistent

---

## Tag Priority Hierarchy

When deciding which tags to apply, use this priority:

1. **Critical**: Semantic version (`1.2.3`), `latest`
2. **Important**: Base image variant (`alpine`, `debian`), Architecture (if not using manifests)
3. **Recommended**: Environment (`prod`, `staging`), Git SHA, Build number
4. **Optional**: Date
---

## Docker Commands Reference

### Build and Tag

```bash
# Single architecture
docker build -t username/image:1.2.3 -t username/image:latest .

# Multi-architecture with buildx
docker buildx build \
  --platform linux/amd64,linux/arm64,linux/arm/v7 \
  -t username/image:1.2.3 \
  -t username/image:latest \
  --push .
```

### Tag Existing Image

```bash
docker tag username/image:1.2.3 username/image:latest
docker tag username/image:1.2.3 username/image:1.2
docker tag username/image:1.2.3 username/image:1
```

### Push Tags

```bash
docker push username/image:1.2.3
docker push username/image:latest
docker push --all-tags username/image  # Push all tags
```

### Create Manifest (Manual Multi-Arch)

```bash
docker manifest create username/image:1.2.3 \
  username/image:1.2.3-amd64 \
  username/image:1.2.3-arm64

docker manifest push username/image:1.2.3
```

---

## Automation Example (CI/CD)

```yaml
# Example GitHub Actions workflow snippet
- name: Docker meta
  id: meta
  uses: docker/metadata-action@v5
  with:
    images: username/myapp
    tags: |
      type=semver,pattern={{version}}
      type=semver,pattern={{major}}.{{minor}}
      type=semver,pattern={{major}}
      type=ref,event=branch
      type=sha,prefix=git-
      type=raw,value=latest,enable={{is_default_branch}}
```

---

## Questions to Ask Before Tagging

1. Who will use this image? (developers, CI/CD, production)
2. What architectures need support? (amd64, arm64, etc.)
3. What base images are required? (alpine, debian, ubuntu)
4. How will versions be managed? (semantic versioning)
5. What metadata is needed for traceability? (git SHA, build number)
6. Which environment is this for? (dev, staging, prod)

---

## Additional Resources

- Docker Tagging Best Practices: https://docs.docker.com/engine/reference/commandline/tag/
- Semantic Versioning: https://semver.org/
- Docker Buildx: https://docs.docker.com/buildx/
- Multi-platform Images: https://docs.docker.com/build/building/multi-platform/
