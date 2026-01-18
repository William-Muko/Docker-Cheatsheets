# Docker Troubleshooting Guide

## 🔍 Common Docker Issues and Solutions

### Container Won't Start

#### Issue: Container exits immediately
```bash
# Check container logs
docker logs container_name

# Check exit code
docker ps -a
# Look for exit codes: 0=success, 1=general error, 125=docker daemon error, 126=container command not executable, 127=container command not found

# Run container interactively to debug
docker run -it --entrypoint /bin/sh image_name

# Check if command exists in container
docker run --rm image_name which command_name
```

#### Issue: Permission denied errors
```bash
# Check file permissions
docker run --rm -v $(pwd):/app alpine ls -la /app

# Fix ownership (development)
sudo chown -R $USER:$USER ./

# Run as current user
docker run -u $(id -u):$(id -g) image_name

# Check Dockerfile USER instruction
docker history image_name
```

#### Issue: Port already in use
```bash
# Check what's using the port
sudo netstat -tulpn | grep :8080
sudo lsof -i :8080

# Kill process using port
sudo kill -9 PID

# Use different port
docker run -p 8081:80 nginx
```

### Image Issues

#### Issue: Image not found
```bash
# Check available images
docker images

# Pull image explicitly
docker pull nginx:latest

# Check image name and tag
docker search nginx

# Build image if Dockerfile exists
docker build -t myapp .
```

#### Issue: Build failures
```bash
# Build with verbose output
docker build --progress=plain --no-cache -t myapp .

# Check Dockerfile syntax
docker build --dry-run -t myapp .

# Build specific stage
docker build --target=development -t myapp:dev .

# Check build context size
du -sh .
# Create .dockerignore to exclude unnecessary files
```

#### Issue: Large image sizes
```bash
# Analyze image layers
docker history image_name

# Check image size
docker images image_name

# Use multi-stage builds
# Use alpine base images
# Remove package caches in same RUN command
RUN apt-get update && apt-get install -y package && rm -rf /var/lib/apt/lists/*
```

### Network Issues

#### Issue: Container can't connect to other containers
```bash
# Check if containers are on same network
docker network ls
docker network inspect network_name

# Test connectivity
docker exec container1 ping container2
docker exec container1 nslookup container2

# Check DNS resolution
docker exec container1 cat /etc/resolv.conf

# Connect containers to same network
docker network create mynetwork
docker network connect mynetwork container1
docker network connect mynetwork container2
```

#### Issue: Can't access container from host
```bash
# Check port mapping
docker ps
docker port container_name

# Test from inside container
docker exec container_name curl localhost:8080

# Check if service is listening on all interfaces
docker exec container_name netstat -tlnp

# Ensure application binds to 0.0.0.0, not 127.0.0.1
```

#### Issue: DNS resolution problems
```bash
# Check container DNS settings
docker exec container_name cat /etc/resolv.conf

# Test external DNS
docker exec container_name nslookup google.com

# Configure custom DNS
docker run --dns=8.8.8.8 image_name

# Check Docker daemon DNS settings
cat /etc/docker/daemon.json
```

### Volume and Storage Issues

#### Issue: Data not persisting
```bash
# Check volume mounts
docker inspect container_name | grep -A 10 "Mounts"

# Verify volume exists
docker volume ls
docker volume inspect volume_name

# Check volume permissions
docker exec container_name ls -la /data

# Test volume mount
docker run --rm -v myvolume:/test alpine touch /test/testfile
docker run --rm -v myvolume:/test alpine ls -la /test
```

#### Issue: Permission denied on volumes
```bash
# Check volume ownership
docker exec container_name ls -la /data

# Fix ownership in container
docker exec container_name chown -R user:group /data

# Use proper user in Dockerfile
USER 1000:1000

# Mount with proper ownership
docker run -v $(pwd):/app --user $(id -u):$(id -g) image_name
```

#### Issue: Volume mount not working
```bash
# Check mount syntax
docker run -v /host/path:/container/path image_name

# Verify host path exists
ls -la /host/path

# Check SELinux context (if applicable)
ls -Z /host/path
# Add :Z flag for SELinux
docker run -v /host/path:/container/path:Z image_name
```

### Performance Issues

#### Issue: Container running slowly
```bash
# Check resource usage
docker stats container_name

# Check system resources
free -h
df -h
top

# Increase resource limits
docker run -m 2g --cpus="2.0" image_name

# Check for resource constraints
docker exec container_name cat /sys/fs/cgroup/memory/memory.limit_in_bytes
```

#### Issue: High memory usage
```bash
# Monitor memory usage
docker stats --no-stream

# Check for memory leaks
docker exec container_name ps aux --sort=-%mem

# Set memory limits
docker run -m 512m image_name

# Use memory-efficient base images
FROM alpine:latest  # instead of ubuntu
```

#### Issue: Slow image builds
```bash
# Use build cache effectively
docker build -t myapp .

# Optimize Dockerfile layer order
# Put frequently changing files last

# Use .dockerignore
echo "node_modules" >> .dockerignore
echo ".git" >> .dockerignore

# Use multi-stage builds
# Build with parallel jobs
docker build --build-arg MAKEFLAGS=-j4 -t myapp .
```

### Docker Compose Issues

#### Issue: Services won't start
```bash
# Check compose file syntax
docker-compose config

# View service logs
docker-compose logs service_name

# Start services individually
docker-compose up service_name

# Check service dependencies
docker-compose ps
```

#### Issue: Environment variables not working
```bash
# Check environment file
cat .env

# Verify variable substitution
docker-compose config

# Check variable precedence
# 1. Compose file environment
# 2. Shell environment variables
# 3. Environment file (.env)

# Debug environment in container
docker-compose exec service_name env
```

#### Issue: Volume mounts not working in Compose
```bash
# Check compose file syntax
docker-compose config

# Verify volume definition
docker-compose config --volumes

# Check volume creation
docker volume ls

# Test volume mount
docker-compose exec service_name ls -la /mounted/path
```

## 🛠️ Debugging Tools and Techniques

### Container Inspection

```bash
# Detailed container information
docker inspect container_name

# Container processes
docker exec container_name ps aux

# Container resource usage
docker stats container_name

# Container file system changes
docker diff container_name

# Container logs with timestamps
docker logs -t container_name

# Follow logs in real-time
docker logs -f container_name
```

### Network Debugging

```bash
# Network connectivity test
docker exec container_name ping -c 3 target_host

# Port connectivity test
docker exec container_name telnet target_host port

# DNS lookup test
docker exec container_name nslookup domain.com

# Network interface information
docker exec container_name ip addr show

# Routing table
docker exec container_name ip route show

# Network connections
docker exec container_name netstat -tulpn
```

### System-Level Debugging

```bash
# Docker daemon logs
journalctl -u docker.service -f

# Docker system information
docker system info

# Docker system events
docker system events

# Disk usage
docker system df
docker system df -v

# Clean up system
docker system prune
docker system prune -a --volumes
```

### Performance Profiling

```bash
# CPU usage monitoring
docker exec container_name top

# Memory usage details
docker exec container_name cat /proc/meminfo

# Disk I/O monitoring
docker exec container_name iostat -x 1

# Network traffic monitoring
docker exec container_name iftop

# Process monitoring
docker exec container_name htop
```

## 🔧 Advanced Troubleshooting

### Container Debugging with nsenter

```bash
# Get container PID
PID=$(docker inspect -f '{{.State.Pid}}' container_name)

# Enter container namespaces
sudo nsenter -t $PID -n -p -i -u -m

# Debug network namespace
sudo nsenter -t $PID -n ip addr show
sudo nsenter -t $PID -n netstat -tulpn
```

### Using Debug Containers

```bash
# Run debug container in same network
docker run -it --rm --network container:target_container nicolaka/netshoot

# Debug with privileged access
docker run -it --rm --privileged --pid container:target_container alpine

# Attach to running container
docker exec -it container_name /bin/bash
```

### Dockerfile Debugging

```bash
# Build and stop at specific layer
docker build --target=debug -t myapp:debug .

# Run intermediate container
docker run -it --rm myapp:debug /bin/sh

# Debug build process
docker build --progress=plain --no-cache -t myapp .

# Check build context
tar -czh . | docker build -
```

## 📊 Monitoring and Alerting

### Health Check Debugging

```bash
# Check health status
docker ps
# Look for (healthy), (unhealthy), (health: starting)

# View health check logs
docker inspect container_name | grep -A 10 Health

# Test health check manually
docker exec container_name curl -f http://localhost:8080/health

# Debug health check command
docker exec container_name /bin/sh -c "health-check-command"
```

### Log Analysis

```bash
# Search logs for errors
docker logs container_name 2>&1 | grep -i error

# Filter logs by timestamp
docker logs --since="2023-01-01T00:00:00" container_name

# Export logs for analysis
docker logs container_name > container.log

# Structured log analysis with jq
docker logs container_name | jq '.level == "error"'
```

## 🚨 Emergency Procedures

### Container Recovery

```bash
# Stop unresponsive container
docker kill container_name

# Force remove container
docker rm -f container_name

# Restart with debug mode
docker run -it --rm --entrypoint /bin/sh image_name

# Recover data from stopped container
docker cp container_name:/data ./recovered_data
```

### System Recovery

```bash
# Restart Docker daemon
sudo systemctl restart docker

# Clean up corrupted state
sudo rm -rf /var/lib/docker/containers/container_id

# Reset Docker to factory defaults (CAUTION: removes all data)
docker system prune -a --volumes
sudo systemctl stop docker
sudo rm -rf /var/lib/docker
sudo systemctl start docker
```

### Data Recovery

```bash
# Backup container data before troubleshooting
docker run --rm -v container_volume:/data -v $(pwd):/backup alpine tar czf /backup/backup.tar.gz -C /data .

# Recover from volume backup
docker run --rm -v container_volume:/data -v $(pwd):/backup alpine tar xzf /backup/backup.tar.gz -C /data

# Export container filesystem
docker export container_name > container_backup.tar
```

## 📋 Troubleshooting Checklist

### Before Starting Troubleshooting
- [ ] Check Docker daemon status: `systemctl status docker`
- [ ] Verify Docker version: `docker --version`
- [ ] Check system resources: `free -h`, `df -h`
- [ ] Review recent changes to configuration
- [ ] Check Docker daemon logs: `journalctl -u docker.service`

### Container Issues
- [ ] Check container status: `docker ps -a`
- [ ] Review container logs: `docker logs container_name`
- [ ] Verify image exists: `docker images`
- [ ] Test container interactively: `docker run -it image_name /bin/sh`
- [ ] Check resource limits: `docker stats`

### Network Issues
- [ ] Verify network configuration: `docker network ls`
- [ ] Test connectivity: `docker exec container ping target`
- [ ] Check port mappings: `docker port container_name`
- [ ] Verify DNS resolution: `docker exec container nslookup domain`
- [ ] Check firewall rules: `iptables -L`

### Storage Issues
- [ ] Check volume mounts: `docker inspect container | grep Mounts`
- [ ] Verify volume exists: `docker volume ls`
- [ ] Test file permissions: `docker exec container ls -la /path`
- [ ] Check disk space: `df -h`
- [ ] Verify SELinux context (if applicable): `ls -Z /path`

### Performance Issues
- [ ] Monitor resource usage: `docker stats`
- [ ] Check system load: `top`, `htop`
- [ ] Review container limits: `docker inspect container`
- [ ] Analyze image layers: `docker history image`
- [ ] Check for resource constraints in cgroups