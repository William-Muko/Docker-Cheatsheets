# Docker Basics Cheatsheet

## 🐳 Essential Docker Commands

### Image Management

```bash
# List images
docker images
docker image ls

# Pull image from registry
docker pull nginx:latest
docker pull ubuntu:20.04

# Build image from Dockerfile
docker build -t myapp:v1.0 .
docker build -t myapp:latest --no-cache .

# Remove images
docker rmi image_id
docker rmi $(docker images -q)  # Remove all images
docker image prune              # Remove dangling images

# Tag images
docker tag source_image:tag target_image:tag
docker tag myapp:v1.0 myregistry.com/myapp:v1.0

# Save/Load images
docker save -o myapp.tar myapp:latest
docker load -i myapp.tar

# Image history and info
docker history image_name
docker inspect image_name
```

### Container Management

```bash
# Run containers
docker run nginx
docker run -d nginx                    # Detached mode
docker run -it ubuntu bash            # Interactive mode
docker run -p 8080:80 nginx          # Port mapping
docker run --name mycontainer nginx   # Named container
docker run -v /host/path:/container/path nginx  # Volume mount

# List containers
docker ps              # Running containers
docker ps -a           # All containers
docker ps -q           # Container IDs only

# Container operations
docker start container_id
docker stop container_id
docker restart container_id
docker pause container_id
docker unpause container_id

# Execute commands in running container
docker exec -it container_id bash
docker exec container_id ls /app

# Container logs
docker logs container_id
docker logs -f container_id    # Follow logs
docker logs --tail 50 container_id

# Remove containers
docker rm container_id
docker rm $(docker ps -aq)    # Remove all containers
docker container prune        # Remove stopped containers
```

### System Information

```bash
# Docker system info
docker info
docker version
docker system df           # Disk usage
docker system events       # Real-time events

# Clean up system
docker system prune        # Remove unused data
docker system prune -a     # Remove all unused data
docker system prune --volumes  # Include volumes
```

## 🔧 Common Docker Run Options

| Option | Description | Example |
|--------|-------------|---------|
| `-d` | Detached mode | `docker run -d nginx` |
| `-it` | Interactive terminal | `docker run -it ubuntu bash` |
| `-p` | Port mapping | `docker run -p 8080:80 nginx` |
| `-v` | Volume mount | `docker run -v /data:/app/data nginx` |
| `--name` | Container name | `docker run --name web nginx` |
| `-e` | Environment variable | `docker run -e NODE_ENV=production node` |
| `--rm` | Auto-remove on exit | `docker run --rm ubuntu echo "hello"` |
| `--network` | Network mode | `docker run --network host nginx` |
| `--restart` | Restart policy | `docker run --restart always nginx` |

## 📊 Container States

- **Created**: Container created but not started
- **Running**: Container is running
- **Paused**: Container processes are paused
- **Restarting**: Container is restarting
- **Exited**: Container has stopped
- **Dead**: Container is in a dead state

## 🎯 Quick Tips

```bash
# Copy files to/from container
docker cp file.txt container_id:/path/
docker cp container_id:/path/file.txt ./

# Container resource usage
docker stats
docker stats container_id

# Inspect container details
docker inspect container_id

# Container processes
docker top container_id

# Container changes
docker diff container_id

# Commit container to image
docker commit container_id new_image:tag
```

## 🔍 Useful Aliases

Add to your `.bashrc` or `.zshrc`:

```bash
alias dps='docker ps'
alias dpsa='docker ps -a'
alias di='docker images'
alias drm='docker rm'
alias drmi='docker rmi'
alias dexec='docker exec -it'
alias dlogs='docker logs -f'
```