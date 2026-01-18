# Docker Security Cheatsheet

## 🔒 Container Security Fundamentals

### Security Principles

1. **Least Privilege** - Run with minimal permissions
2. **Defense in Depth** - Multiple security layers
3. **Immutable Infrastructure** - Containers should be stateless
4. **Regular Updates** - Keep base images and dependencies current
5. **Monitoring & Logging** - Track security events

## 👤 User and Permission Management

### Non-Root User Configuration

```dockerfile
# Create and use non-root user
FROM alpine:latest

# Create user and group
RUN addgroup -g 1001 -S appgroup && \
    adduser -S appuser -u 1001 -G appgroup

# Set ownership of application directory
COPY --chown=appuser:appgroup . /app
WORKDIR /app

# Switch to non-root user
USER appuser

CMD ["./app"]
```

### Runtime User Security

```bash
# Run container as specific user
docker run -u 1001:1001 myapp

# Run with current user (development)
docker run -u $(id -u):$(id -g) myapp

# Check user in running container
docker exec container_name whoami
docker exec container_name id
```

## 🛡️ Image Security

### Secure Base Images

```dockerfile
# Use official, minimal base images
FROM node:16-alpine
# Instead of: FROM node:16

# Use specific tags, not latest
FROM nginx:1.21.6-alpine
# Instead of: FROM nginx:latest

# Use distroless images for production
FROM gcr.io/distroless/java:11
COPY app.jar /app.jar
ENTRYPOINT ["java", "-jar", "/app.jar"]
```

### Image Scanning

```bash
# Scan with Docker Scout
docker scout cves myapp:latest

# Scan with Trivy
trivy image myapp:latest

# Scan with Snyk
snyk container test myapp:latest

# Scan during build
docker build --security-opt seccomp=unconfined -t myapp .
```

### Multi-Stage Build Security

```dockerfile
# Build stage with build tools
FROM node:16-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

# Production stage - minimal attack surface
FROM node:16-alpine AS production
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001
WORKDIR /app
COPY --from=builder --chown=nextjs:nodejs /app/node_modules ./node_modules
COPY --chown=nextjs:nodejs . .
USER nextjs
CMD ["npm", "start"]
```

## 🔐 Secrets Management

### Docker Secrets (Swarm)

```bash
# Create secret
echo "mysecretpassword" | docker secret create db_password -

# Use secret in service
docker service create \
  --name myapp \
  --secret db_password \
  myapp:latest
```

### Secrets in Compose

```yaml
version: '3.8'

services:
  web:
    image: myapp
    secrets:
      - db_password
      - api_key
    environment:
      - DB_PASSWORD_FILE=/run/secrets/db_password

secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_key:
    external: true
```

### Environment Variable Security

```dockerfile
# ❌ Bad - Secrets in environment variables
ENV API_KEY=secret123
ENV DB_PASSWORD=password123

# ✅ Good - Use secret files
COPY --chown=app:app secrets/ /run/secrets/
```

```bash
# Use secret files instead of env vars
docker run -v ./secrets:/run/secrets:ro myapp

# Or use init containers to fetch secrets
docker run --rm -v secrets:/secrets vault-init
docker run -v secrets:/run/secrets:ro myapp
```

## 🌐 Network Security

### Network Isolation

```yaml
version: '3.8'

services:
  web:
    image: nginx
    networks:
      - frontend
    ports:
      - "80:80"

  api:
    image: myapi
    networks:
      - frontend
      - backend
    # No external ports exposed

  db:
    image: postgres
    networks:
      - backend  # Only backend access
    environment:
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # No external access
```

### Firewall Configuration

```bash
# Docker iptables rules
# Add custom rules to DOCKER-USER chain
iptables -I DOCKER-USER -s 172.17.0.0/16 -d 192.168.1.0/24 -j DROP

# Block container internet access
iptables -I DOCKER-USER -i docker0 -o eth0 -j DROP
iptables -I DOCKER-USER -i docker0 -o eth0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
```

## 🔧 Runtime Security

### Security Options

```bash
# Disable new privileges
docker run --security-opt no-new-privileges myapp

# Use custom seccomp profile
docker run --security-opt seccomp=./seccomp-profile.json myapp

# Use custom AppArmor profile
docker run --security-opt apparmor=docker-nginx myapp

# Drop capabilities
docker run --cap-drop ALL --cap-add NET_BIND_SERVICE nginx

# Read-only root filesystem
docker run --read-only --tmpfs /tmp myapp
```

### Capability Management

```bash
# Drop all capabilities and add only needed ones
docker run \
  --cap-drop ALL \
  --cap-add NET_BIND_SERVICE \
  --cap-add CHOWN \
  nginx

# Common capabilities to drop
docker run \
  --cap-drop NET_RAW \
  --cap-drop SYS_ADMIN \
  --cap-drop SYS_TIME \
  myapp
```

### Resource Limits

```bash
# Memory limits
docker run -m 512m myapp

# CPU limits
docker run --cpus="1.5" myapp

# PID limits
docker run --pids-limit 100 myapp

# Ulimits
docker run --ulimit nofile=1024:1024 myapp
```

## 📋 Secure Dockerfile Practices

### Complete Secure Dockerfile

```dockerfile
# Use specific, minimal base image
FROM node:16.17.0-alpine AS base

# Install security updates
RUN apk update && apk upgrade && \
    apk add --no-cache dumb-init && \
    rm -rf /var/cache/apk/*

# Create non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nextjs -u 1001

# Set working directory
WORKDIR /app

# Copy package files with proper ownership
COPY --chown=nextjs:nodejs package*.json ./

# Install dependencies
RUN npm ci --only=production && \
    npm cache clean --force

# Copy application code
COPY --chown=nextjs:nodejs . .

# Remove unnecessary files
RUN rm -rf .git .gitignore README.md

# Switch to non-root user
USER nextjs

# Use dumb-init as PID 1
ENTRYPOINT ["dumb-init", "--"]

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

# Start application
CMD ["node", "server.js"]
```

### Security Scanning in CI/CD

```yaml
# .github/workflows/security.yml
name: Security Scan

on: [push, pull_request]

jobs:
  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Build image
        run: docker build -t myapp:${{ github.sha }} .
      
      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: 'myapp:${{ github.sha }}'
          format: 'sarif'
          output: 'trivy-results.sarif'
      
      - name: Upload Trivy scan results
        uses: github/codeql-action/upload-sarif@v2
        with:
          sarif_file: 'trivy-results.sarif'
```

## 🔍 Security Monitoring

### Container Security Monitoring

```bash
# Monitor container processes
docker exec container_name ps aux

# Check for privilege escalation
docker exec container_name cat /proc/self/status | grep Cap

# Monitor file changes
docker exec container_name find / -type f -newer /tmp/baseline

# Network connections
docker exec container_name netstat -tulpn
```

### Log Security Events

```yaml
version: '3.8'

services:
  app:
    image: myapp
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
        labels: "security.level=high"

  security-monitor:
    image: falcosecurity/falco
    privileged: true
    volumes:
      - /var/run/docker.sock:/host/var/run/docker.sock
      - /dev:/host/dev
      - /proc:/host/proc:ro
      - /boot:/host/boot:ro
      - /lib/modules:/host/lib/modules:ro
      - /usr:/host/usr:ro
```

## 🛠️ Security Tools and Utilities

### Container Security Tools

```bash
# Docker Bench Security
git clone https://github.com/docker/docker-bench-security.git
cd docker-bench-security
sudo sh docker-bench-security.sh

# Anchore Engine
docker run -d --name anchore-engine \
  -p 8228:8228 \
  anchore/anchore-engine:latest

# Clair vulnerability scanner
docker run -d --name clair \
  -p 6060:6060 \
  quay.io/coreos/clair:latest
```

### Runtime Security

```bash
# Falco for runtime security
docker run -i -t \
  --name falco \
  --privileged \
  -v /var/run/docker.sock:/host/var/run/docker.sock \
  -v /dev:/host/dev \
  -v /proc:/host/proc:ro \
  falcosecurity/falco
```

## 🔒 Production Security Checklist

### Image Security
- [ ] Use minimal base images (Alpine, Distroless)
- [ ] Use specific image tags, not `latest`
- [ ] Scan images for vulnerabilities
- [ ] Remove unnecessary packages and files
- [ ] Use multi-stage builds
- [ ] Sign images with Docker Content Trust

### Container Runtime
- [ ] Run as non-root user
- [ ] Use read-only root filesystem
- [ ] Drop unnecessary capabilities
- [ ] Set resource limits
- [ ] Use security profiles (seccomp, AppArmor)
- [ ] Enable no-new-privileges

### Network Security
- [ ] Use custom networks, not default bridge
- [ ] Implement network segmentation
- [ ] Use internal networks for databases
- [ ] Configure firewall rules
- [ ] Use TLS for inter-service communication

### Secrets Management
- [ ] Never embed secrets in images
- [ ] Use Docker secrets or external secret management
- [ ] Rotate secrets regularly
- [ ] Use least privilege access
- [ ] Audit secret access

### Monitoring & Logging
- [ ] Enable container logging
- [ ] Monitor for security events
- [ ] Set up alerting for anomalies
- [ ] Regular security audits
- [ ] Implement runtime security monitoring

## 🚨 Incident Response

### Security Incident Handling

```bash
# Stop compromised container immediately
docker stop container_name

# Preserve container for forensics
docker commit container_name evidence:$(date +%Y%m%d-%H%M%S)

# Collect logs
docker logs container_name > incident-logs.txt

# Check container changes
docker diff container_name

# Inspect container configuration
docker inspect container_name > container-config.json

# Network analysis
docker exec container_name netstat -tulpn > network-connections.txt
```

### Recovery Procedures

```bash
# Remove compromised containers
docker rm -f container_name

# Remove compromised images
docker rmi image_name

# Clean up networks and volumes if needed
docker network prune
docker volume prune

# Redeploy from clean images
docker-compose down
docker-compose pull
docker-compose up -d
```