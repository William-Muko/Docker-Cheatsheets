# Docker Compose Cheatsheet

## 🐙 Docker Compose Commands

### Basic Operations

```bash
# Start services
docker-compose up
docker-compose up -d              # Detached mode
docker-compose up --build         # Rebuild images
docker-compose up service_name    # Start specific service

# Stop services
docker-compose down
docker-compose down -v            # Remove volumes
docker-compose down --rmi all     # Remove images
docker-compose stop
docker-compose stop service_name

# View services
docker-compose ps
docker-compose ps -a
docker-compose top               # Show running processes

# Logs
docker-compose logs
docker-compose logs -f           # Follow logs
docker-compose logs service_name
docker-compose logs --tail=50 service_name

# Execute commands
docker-compose exec service_name bash
docker-compose exec web python manage.py migrate
docker-compose run service_name command
```

### Build and Images

```bash
# Build services
docker-compose build
docker-compose build --no-cache
docker-compose build service_name

# Pull images
docker-compose pull
docker-compose pull service_name

# Push images
docker-compose push
```

### Configuration and Validation

```bash
# Validate compose file
docker-compose config
docker-compose config -q         # Quiet mode

# View configuration
docker-compose config --services
docker-compose config --volumes
```

## 📄 Docker Compose File Structure

### Basic docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    environment:
      - DEBUG=1
    depends_on:
      - db
      - redis

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data
    ports:
      - "5432:5432"

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:

networks:
  default:
    driver: bridge
```

### Advanced Configuration

```yaml
version: '3.8'

services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.prod
      args:
        - NODE_ENV=production
    image: myapp:latest
    container_name: web_container
    restart: unless-stopped
    ports:
      - "80:8000"
    volumes:
      - ./app:/app:ro
      - static_volume:/app/static
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/myapp
    env_file:
      - .env
    depends_on:
      db:
        condition: service_healthy
    networks:
      - frontend
      - backend
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql:ro
    secrets:
      - db_password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U user -d myapp"]
      interval: 10s
      timeout: 5s
      retries: 5

volumes:
  postgres_data:
    driver: local
  static_volume:

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

## 🔧 Service Configuration Options

### Build Configuration

```yaml
services:
  web:
    build:
      context: .
      dockerfile: Dockerfile.dev
      args:
        - NODE_ENV=development
        - API_KEY=${API_KEY}
      target: development
      cache_from:
        - myapp:latest
```

### Volume Types

```yaml
services:
  app:
    volumes:
      # Bind mount
      - ./app:/app
      # Named volume
      - data_volume:/data
      # Anonymous volume
      - /tmp
      # Read-only mount
      - ./config:/config:ro
      # Tmpfs mount
      - type: tmpfs
        target: /tmp
        tmpfs:
          size: 100M
```

### Network Configuration

```yaml
services:
  web:
    networks:
      - frontend
      - backend
    # Custom network settings
    networks:
      frontend:
        ipv4_address: 172.20.0.2
        aliases:
          - web-server
```

### Environment Variables

```yaml
services:
  web:
    environment:
      - NODE_ENV=production
      - API_KEY=${API_KEY}
      - DEBUG=false
    env_file:
      - .env
      - .env.local
```

## 🎯 Production Patterns

### Multi-Stage Build with Compose

```yaml
# docker-compose.yml
version: '3.8'
services:
  web:
    build:
      context: .
      target: production
    ports:
      - "80:8000"

# docker-compose.override.yml (development)
version: '3.8'
services:
  web:
    build:
      target: development
    volumes:
      - .:/app
    ports:
      - "8000:8000"
    environment:
      - DEBUG=1
```

### Health Checks

```yaml
services:
  web:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
  
  db:
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5
```

### Resource Limits

```yaml
services:
  web:
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
      restart_policy:
        condition: on-failure
        delay: 5s
        max_attempts: 3
```

## 🔍 Debugging and Troubleshooting

```bash
# View service logs
docker-compose logs service_name
docker-compose logs --tail=100 -f service_name

# Check service status
docker-compose ps
docker-compose top

# Validate configuration
docker-compose config
docker-compose config --quiet

# Override files for different environments
docker-compose -f docker-compose.yml -f docker-compose.prod.yml up

# Scale services
docker-compose up --scale web=3

# Restart specific service
docker-compose restart service_name

# Remove everything
docker-compose down -v --rmi all --remove-orphans
```

## 📚 Environment Files

### .env file example

```bash
# Database
POSTGRES_DB=myapp
POSTGRES_USER=user
POSTGRES_PASSWORD=secretpassword

# Application
NODE_ENV=production
API_KEY=your-api-key
DEBUG=false

# Ports
WEB_PORT=8000
DB_PORT=5432
```

## 🎨 Useful Compose Aliases

```bash
alias dc='docker-compose'
alias dcu='docker-compose up'
alias dcd='docker-compose down'
alias dcb='docker-compose build'
alias dcl='docker-compose logs'
alias dcp='docker-compose ps'
alias dce='docker-compose exec'
```