# Docker Volumes & Storage Cheatsheet

## 💾 Storage Types in Docker

### Volume Types Comparison

| Type | Description | Use Case | Persistence |
|------|-------------|----------|-------------|
| **Volumes** | Managed by Docker | Production data | High |
| **Bind Mounts** | Host filesystem path | Development, config | Medium |
| **tmpfs** | Memory-based | Temporary data | None |

## 📁 Volume Management Commands

### Basic Volume Operations

```bash
# List volumes
docker volume ls

# Create volume
docker volume create myvolume
docker volume create --driver local myvolume

# Inspect volume
docker volume inspect myvolume

# Remove volumes
docker volume rm myvolume
docker volume prune              # Remove unused volumes

# Volume with options
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.1,rw \
  --opt device=:/path/to/dir \
  nfs-volume
```

### Volume Usage with Containers

```bash
# Named volume
docker run -v myvolume:/data nginx

# Anonymous volume
docker run -v /data nginx

# Bind mount
docker run -v /host/path:/container/path nginx
docker run -v $(pwd):/app nginx

# Read-only mount
docker run -v myvolume:/data:ro nginx
docker run -v /host/path:/container/path:ro nginx

# Multiple volumes
docker run -v vol1:/data1 -v vol2:/data2 nginx
```

## 🔧 Advanced Volume Configuration

### Volume Drivers and Options

```bash
# Local driver with options
docker volume create \
  --driver local \
  --opt type=ext4 \
  --opt device=/dev/sdb1 \
  myvolume

# NFS volume
docker volume create \
  --driver local \
  --opt type=nfs \
  --opt o=addr=nfs-server.example.com,rw \
  --opt device=:/exported/path \
  nfs-volume

# CIFS/SMB volume
docker volume create \
  --driver local \
  --opt type=cifs \
  --opt o=username=user,password=pass,uid=1000,gid=1000 \
  --opt device=//server/share \
  smb-volume
```

### tmpfs Mounts

```bash
# tmpfs mount (memory-based)
docker run --tmpfs /tmp nginx
docker run --tmpfs /tmp:rw,noexec,nosuid,size=100m nginx

# Mount type syntax
docker run --mount type=tmpfs,destination=/tmp,tmpfs-size=100m nginx
```

## 🐳 Docker Compose Volume Configuration

### Basic Volume Usage

```yaml
version: '3.8'

services:
  web:
    image: nginx
    volumes:
      - web_data:/var/www/html
      - ./config:/etc/nginx/conf.d:ro
      - /var/log/nginx

  db:
    image: postgres
    volumes:
      - db_data:/var/lib/postgresql/data
    environment:
      POSTGRES_DB: myapp

volumes:
  web_data:
  db_data:
```

### Advanced Volume Configuration

```yaml
version: '3.8'

services:
  app:
    image: myapp
    volumes:
      # Named volume with driver options
      - type: volume
        source: app_data
        target: /data
        volume:
          nocopy: true
      
      # Bind mount
      - type: bind
        source: ./app
        target: /app
        bind:
          propagation: rprivate
      
      # tmpfs mount
      - type: tmpfs
        target: /tmp
        tmpfs:
          size: 100M

volumes:
  app_data:
    driver: local
    driver_opts:
      type: nfs
      o: addr=nfs-server,rw
      device: ":/exported/path"
```

### External Volumes

```yaml
version: '3.8'

services:
  web:
    image: nginx
    volumes:
      - shared_data:/data

volumes:
  shared_data:
    external: true
    # Or specify external name
    # external:
    #   name: actual_volume_name
```

## 🔒 Volume Security and Permissions

### User and Permission Management

```bash
# Run container with specific user
docker run -u 1000:1000 -v myvolume:/data nginx

# Set ownership in Dockerfile
FROM nginx
RUN chown -R nginx:nginx /var/www/html
USER nginx
```

### Dockerfile Volume Best Practices

```dockerfile
FROM nginx:alpine

# Create volume mount point
VOLUME ["/var/log/nginx", "/var/cache/nginx"]

# Set proper permissions before VOLUME instruction
RUN mkdir -p /app/data && \
    chown -R nginx:nginx /app/data

VOLUME ["/app/data"]

USER nginx
```

## 📊 Volume Backup and Restore

### Backup Strategies

```bash
# Backup volume to tar file
docker run --rm \
  -v myvolume:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .

# Backup with timestamp
docker run --rm \
  -v myvolume:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/backup-$(date +%Y%m%d-%H%M%S).tar.gz -C /data .

# Backup database volume
docker run --rm \
  -v db_data:/var/lib/postgresql/data \
  -v $(pwd):/backup \
  postgres:13 pg_dump -U user -d mydb > /backup/db_backup.sql
```

### Restore Operations

```bash
# Restore from tar file
docker run --rm \
  -v myvolume:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data

# Restore database
docker run --rm \
  -v db_data:/var/lib/postgresql/data \
  -v $(pwd):/backup \
  postgres:13 psql -U user -d mydb < /backup/db_backup.sql
```

### Automated Backup with Compose

```yaml
version: '3.8'

services:
  app:
    image: myapp
    volumes:
      - app_data:/data

  backup:
    image: alpine
    volumes:
      - app_data:/data:ro
      - ./backups:/backup
    command: >
      sh -c "
        while true; do
          tar czf /backup/backup-$$(date +%Y%m%d-%H%M%S).tar.gz -C /data .
          find /backup -name '*.tar.gz' -mtime +7 -delete
          sleep 86400
        done
      "

volumes:
  app_data:
```

## 🔍 Volume Monitoring and Troubleshooting

### Volume Information

```bash
# Check volume usage
docker system df -v

# Inspect volume details
docker volume inspect myvolume

# Find containers using volume
docker ps -a --filter volume=myvolume

# Check volume mount points
docker inspect container_name | grep -A 10 "Mounts"
```

### Performance Monitoring

```bash
# Monitor I/O performance
docker exec container_name iostat -x 1

# Check disk usage in container
docker exec container_name df -h

# Monitor file system events
docker exec container_name inotifywait -m /data
```

### Common Issues and Solutions

```bash
# Permission denied errors
# Fix: Ensure proper ownership
docker exec container_name chown -R user:group /data

# Volume not mounting
# Check: Volume exists and path is correct
docker volume ls
docker volume inspect volume_name

# Performance issues
# Check: Volume driver and storage backend
docker volume inspect volume_name | grep Driver

# Data not persisting
# Verify: Volume is properly mounted
docker inspect container_name | grep -A 5 "Mounts"
```

## 🎯 Production Patterns

### Database Volume Management

```yaml
version: '3.8'

services:
  postgres:
    image: postgres:13
    volumes:
      - postgres_data:/var/lib/postgresql/data
      - ./init:/docker-entrypoint-initdb.d:ro
    environment:
      POSTGRES_DB: myapp
      POSTGRES_USER: user
      POSTGRES_PASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password

  postgres_backup:
    image: postgres:13
    volumes:
      - postgres_data:/var/lib/postgresql/data:ro
      - backup_data:/backup
    environment:
      PGPASSWORD_FILE: /run/secrets/db_password
    secrets:
      - db_password
    command: >
      bash -c "
        while true; do
          pg_dump -h postgres -U user myapp > /backup/backup-$$(date +%Y%m%d-%H%M%S).sql
          find /backup -name '*.sql' -mtime +30 -delete
          sleep 86400
        done
      "

volumes:
  postgres_data:
    driver: local
  backup_data:
    driver: local

secrets:
  db_password:
    file: ./secrets/db_password.txt
```

### Log Management

```yaml
version: '3.8'

services:
  web:
    image: nginx
    volumes:
      - web_logs:/var/log/nginx
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  logrotate:
    image: alpine
    volumes:
      - web_logs:/logs
    command: >
      sh -c "
        while true; do
          find /logs -name '*.log' -size +100M -exec gzip {} \;
          find /logs -name '*.gz' -mtime +30 -delete
          sleep 3600
        done
      "

volumes:
  web_logs:
```

### Shared Storage for Scaling

```yaml
version: '3.8'

services:
  web:
    image: nginx
    volumes:
      - shared_content:/var/www/html:ro
    deploy:
      replicas: 3

  content_manager:
    image: myapp
    volumes:
      - shared_content:/app/content
    deploy:
      replicas: 1

volumes:
  shared_content:
    driver: local
    driver_opts:
      type: nfs
      o: addr=nfs-server.example.com,rw
      device: ":/shared/content"
```

## 🚀 Performance Optimization

### Volume Performance Tips

```bash
# Use appropriate volume drivers
# Local: Best performance for single host
# NFS: Good for shared storage
# Block storage: Best for databases

# Optimize mount options
docker volume create \
  --driver local \
  --opt type=ext4 \
  --opt o=defaults,noatime \
  fast-volume

# Use tmpfs for temporary data
docker run --tmpfs /tmp:rw,noexec,nosuid,size=1g myapp

# Separate volumes by I/O patterns
# Fast SSD for databases
# Slower storage for logs and backups
```

### Storage Drivers

```bash
# Check current storage driver
docker info | grep "Storage Driver"

# Configure storage driver in daemon.json
{
  "storage-driver": "overlay2",
  "storage-opts": [
    "overlay2.override_kernel_check=true"
  ]
}
```

## 📋 Volume Best Practices

1. **Use named volumes** for persistent data
2. **Bind mounts** for development and configuration
3. **tmpfs** for sensitive temporary data
4. **Regular backups** of important volumes
5. **Monitor disk usage** and set up alerts
6. **Use appropriate drivers** for your use case
7. **Set proper permissions** and ownership
8. **Implement log rotation** for log volumes
9. **Use external volumes** for shared data
10. **Test backup and restore** procedures regularly