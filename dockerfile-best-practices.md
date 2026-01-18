# Dockerfile Best Practices

## 🏗️ Dockerfile Structure and Best Practices

### Basic Dockerfile Template

```dockerfile
# Use specific version tags
FROM node:16-alpine AS base

# Set working directory
WORKDIR /app

# Copy package files first (better caching)
COPY package*.json ./

# Install dependencies
RUN npm ci --only=production && npm cache clean --force

# Copy application code
COPY . .

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

# Change ownership
RUN chown -R nextjs:nodejs /app
USER nextjs

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

# Start application
CMD ["npm", "start"]
```

## 🎯 Multi-Stage Build Example

### Node.js Application

```dockerfile
# Build stage
FROM node:16-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (including dev)
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build

# Production stage
FROM node:16-alpine AS production

WORKDIR /app

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

# Copy package files
COPY package*.json ./

# Install only production dependencies
RUN npm ci --only=production && npm cache clean --force

# Copy built application from builder stage
COPY --from=builder --chown=nextjs:nodejs /app/dist ./dist
COPY --from=builder --chown=nextjs:nodejs /app/public ./public

# Switch to non-root user
USER nextjs

EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

CMD ["npm", "start"]
```

### Python Application

```dockerfile
# Build stage
FROM python:3.9-slim AS builder

WORKDIR /app

# Install system dependencies
RUN apt-get update && apt-get install -y \
    build-essential \
    && rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --user --no-cache-dir -r requirements.txt

# Production stage
FROM python:3.9-slim AS production

WORKDIR /app

# Install runtime dependencies
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user
RUN useradd --create-home --shell /bin/bash app

# Copy Python packages from builder
COPY --from=builder /root/.local /home/app/.local

# Copy application code
COPY --chown=app:app . .

# Switch to non-root user
USER app

# Update PATH
ENV PATH=/home/app/.local/bin:$PATH

EXPOSE 8000

HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:8000/health || exit 1

CMD ["python", "app.py"]
```

## 🔧 Optimization Techniques

### Layer Caching Optimization

```dockerfile
# ❌ Bad - Changes in code invalidate dependency cache
FROM node:16-alpine
WORKDIR /app
COPY . .
RUN npm install

# ✅ Good - Dependencies cached separately
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
```

### Minimize Image Size

```dockerfile
# Use alpine images
FROM node:16-alpine

# Multi-stage builds
FROM golang:1.19-alpine AS builder
WORKDIR /app
COPY . .
RUN go build -o main .

FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /root/
COPY --from=builder /app/main .
CMD ["./main"]

# Remove package managers and caches
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Use .dockerignore
# Create .dockerignore file:
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.nyc_output
coverage
.nyc_output
```

### Security Best Practices

```dockerfile
# Use specific tags, not latest
FROM node:16.17.0-alpine

# Run as non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001
USER nextjs

# Use COPY instead of ADD
COPY package*.json ./

# Scan for vulnerabilities
# Use tools like Snyk, Trivy, or Clair

# Set proper file permissions
COPY --chown=nextjs:nodejs . .

# Use secrets for sensitive data
RUN --mount=type=secret,id=api_key \
    API_KEY=$(cat /run/secrets/api_key) && \
    echo "API_KEY=$API_KEY" > .env

# Minimize attack surface
RUN rm -rf /tmp/* /var/tmp/*
```

## 📋 Dockerfile Instructions Reference

### Essential Instructions

```dockerfile
# Base image
FROM ubuntu:20.04

# Maintainer info
LABEL maintainer="devops@company.com"
LABEL version="1.0"
LABEL description="My application"

# Set working directory
WORKDIR /app

# Copy files
COPY src/ ./src/
COPY --from=builder /app/dist ./dist

# Add files (with extraction for archives)
ADD https://example.com/file.tar.gz /tmp/

# Run commands
RUN apt-get update && apt-get install -y \
    curl \
    && rm -rf /var/lib/apt/lists/*

# Set environment variables
ENV NODE_ENV=production
ENV PATH="/app/bin:${PATH}"

# Expose ports
EXPOSE 8080 8443

# Set volumes
VOLUME ["/data", "/logs"]

# Set user
USER 1001

# Entry point (always executed)
ENTRYPOINT ["docker-entrypoint.sh"]

# Default command (can be overridden)
CMD ["npm", "start"]

# Health check
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD curl -f http://localhost:8080/health || exit 1

# Build arguments
ARG NODE_VERSION=16
ARG BUILD_DATE
```

## 🎨 Language-Specific Examples

### Java Spring Boot

```dockerfile
FROM openjdk:11-jre-slim AS production

WORKDIR /app

# Create non-root user
RUN useradd --create-home --shell /bin/bash spring

# Copy JAR file
COPY --chown=spring:spring target/app.jar app.jar

USER spring

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
    CMD curl -f http://localhost:8080/actuator/health || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Go Application

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder

WORKDIR /app

# Copy go mod files
COPY go.mod go.sum ./
RUN go mod download

# Copy source code
COPY . .

# Build binary
RUN CGO_ENABLED=0 GOOS=linux go build -a -installsuffix cgo -o main .

# Production stage
FROM alpine:latest

RUN apk --no-cache add ca-certificates
WORKDIR /root/

# Copy binary from builder
COPY --from=builder /app/main .

EXPOSE 8080

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
    CMD wget --no-verbose --tries=1 --spider http://localhost:8080/health || exit 1

CMD ["./main"]
```

### PHP Application

```dockerfile
FROM php:8.1-fpm-alpine

WORKDIR /var/www/html

# Install system dependencies
RUN apk add --no-cache \
    git \
    curl \
    libpng-dev \
    oniguruma-dev \
    libxml2-dev \
    zip \
    unzip

# Install PHP extensions
RUN docker-php-ext-install pdo_mysql mbstring exif pcntl bcmath gd

# Install Composer
COPY --from=composer:latest /usr/bin/composer /usr/bin/composer

# Copy composer files
COPY composer.json composer.lock ./

# Install dependencies
RUN composer install --no-dev --optimize-autoloader

# Copy application code
COPY . .

# Set permissions
RUN chown -R www-data:www-data /var/www/html

USER www-data

EXPOSE 9000

CMD ["php-fpm"]
```

## 🔍 Debugging Dockerfiles

### Build with Debug Info

```bash
# Build with progress output
docker build --progress=plain -t myapp .

# Build specific stage
docker build --target=builder -t myapp:builder .

# Build with build args
docker build --build-arg NODE_ENV=development -t myapp .

# No cache build
docker build --no-cache -t myapp .
```

### Inspect Build Layers

```bash
# View image layers
docker history myapp:latest

# Inspect image
docker inspect myapp:latest

# Run intermediate container for debugging
docker run -it --rm myapp:builder /bin/sh
```

## 📚 Common Patterns

### Init Container Pattern

```dockerfile
FROM alpine:latest AS init

RUN apk add --no-cache curl

COPY init-script.sh /init-script.sh
RUN chmod +x /init-script.sh

FROM node:16-alpine AS app

COPY --from=init /init-script.sh /init-script.sh
COPY . .

CMD ["/init-script.sh", "&&", "npm", "start"]
```

### Configuration Management

```dockerfile
FROM nginx:alpine

# Copy configuration templates
COPY nginx.conf.template /etc/nginx/nginx.conf.template
COPY docker-entrypoint.sh /docker-entrypoint.sh

RUN chmod +x /docker-entrypoint.sh

ENTRYPOINT ["/docker-entrypoint.sh"]
CMD ["nginx", "-g", "daemon off;"]
```

## ⚡ Performance Tips

1. **Use .dockerignore** - Exclude unnecessary files
2. **Order layers by change frequency** - Put stable layers first
3. **Combine RUN commands** - Reduce layer count
4. **Use multi-stage builds** - Keep final image small
5. **Choose appropriate base images** - Alpine for size, Ubuntu for compatibility
6. **Clean up in same layer** - Remove caches and temp files
7. **Use specific tags** - Avoid `latest` for reproducibility