# Docker Networking Cheatsheet

## 🌐 Docker Network Types

### Default Network Drivers

| Driver | Description | Use Case |
|--------|-------------|----------|
| `bridge` | Default network driver | Single host networking |
| `host` | Remove network isolation | High performance, port conflicts |
| `none` | Disable networking | Maximum security isolation |
| `overlay` | Multi-host networking | Docker Swarm clusters |
| `macvlan` | Assign MAC address | Legacy app integration |

## 🔧 Network Management Commands

### Basic Network Operations

```bash
# List networks
docker network ls

# Inspect network
docker network inspect bridge
docker network inspect network_name

# Create networks
docker network create mynetwork
docker network create --driver bridge mybridge
docker network create --driver overlay myoverlay

# Remove networks
docker network rm network_name
docker network prune              # Remove unused networks

# Connect/disconnect containers
docker network connect network_name container_name
docker network disconnect network_name container_name
```

### Network Creation with Options

```bash
# Bridge network with custom subnet
docker network create \
  --driver bridge \
  --subnet=172.20.0.0/16 \
  --ip-range=172.20.240.0/20 \
  --gateway=172.20.0.1 \
  mybridge

# Overlay network for Swarm
docker network create \
  --driver overlay \
  --attachable \
  myoverlay

# Macvlan network
docker network create \
  --driver macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  mymacvlan
```

## 🐳 Container Networking

### Running Containers with Networks

```bash
# Use default bridge
docker run -d nginx

# Use specific network
docker run -d --network mynetwork nginx

# Use host networking
docker run -d --network host nginx

# Disable networking
docker run -d --network none alpine

# Multiple networks
docker run -d --network net1 nginx
docker network connect net2 container_name

# Custom IP address
docker run -d --network mynetwork --ip 172.20.0.10 nginx
```

### Port Mapping

```bash
# Map single port
docker run -p 8080:80 nginx

# Map multiple ports
docker run -p 8080:80 -p 8443:443 nginx

# Map to specific interface
docker run -p 127.0.0.1:8080:80 nginx

# Map random port
docker run -P nginx

# UDP port mapping
docker run -p 53:53/udp dns-server
```

## 🔗 Container Communication

### Bridge Network Communication

```bash
# Create custom bridge network
docker network create --driver bridge myapp-network

# Run containers on same network
docker run -d --name web --network myapp-network nginx
docker run -d --name api --network myapp-network node:alpine

# Containers can communicate using container names
# web container can reach api container at: http://api:3000
```

### Service Discovery

```bash
# Automatic DNS resolution
docker run -d --name database --network mynetwork postgres
docker run -d --name webapp --network mynetwork \
  -e DATABASE_URL=postgresql://user:pass@database:5432/mydb \
  myapp

# Custom hostname
docker run -d --name db --hostname database --network mynetwork postgres

# Network aliases
docker run -d --name db --network mynetwork --network-alias database postgres
```

## 🏗️ Docker Compose Networking

### Default Compose Network

```yaml
version: '3.8'

services:
  web:
    image: nginx
    ports:
      - "8080:80"
  
  api:
    image: node:alpine
    # Can communicate with web service at: http://web:80
```

### Custom Networks in Compose

```yaml
version: '3.8'

services:
  web:
    image: nginx
    networks:
      - frontend
      - backend
    ports:
      - "80:80"

  api:
    image: node:alpine
    networks:
      - backend
      - database

  db:
    image: postgres
    networks:
      - database

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
  database:
    driver: bridge
    internal: true  # No external access
```

### Advanced Network Configuration

```yaml
version: '3.8'

services:
  web:
    image: nginx
    networks:
      frontend:
        ipv4_address: 172.20.0.2
        aliases:
          - webserver
          - www

networks:
  frontend:
    driver: bridge
    ipam:
      config:
        - subnet: 172.20.0.0/16
          gateway: 172.20.0.1
    driver_opts:
      com.docker.network.bridge.name: "mybridge"
      com.docker.network.bridge.enable_icc: "true"
```

## 🔒 Network Security

### Network Isolation

```bash
# Internal network (no external access)
docker network create --internal myinternal

# Containers on internal network
docker run -d --network myinternal --name app1 alpine
docker run -d --network myinternal --name app2 alpine
# app1 and app2 can communicate, but no internet access
```

### Firewall Rules

```bash
# Docker automatically creates iptables rules
# View Docker-related iptables rules
sudo iptables -L DOCKER
sudo iptables -L DOCKER-USER

# Custom iptables rules (add to DOCKER-USER chain)
sudo iptables -I DOCKER-USER -s 172.17.0.0/16 -d 192.168.1.0/24 -j DROP
```

## 🌍 Multi-Host Networking

### Docker Swarm Overlay Networks

```bash
# Initialize swarm
docker swarm init

# Create overlay network
docker network create --driver overlay --attachable myoverlay

# Deploy service on overlay network
docker service create --name web --network myoverlay --replicas 3 nginx

# Standalone containers on overlay (requires --attachable)
docker run -d --network myoverlay --name standalone nginx
```

### External Network Integration

```bash
# Macvlan for direct network access
docker network create \
  --driver macvlan \
  --subnet=192.168.1.0/24 \
  --gateway=192.168.1.1 \
  -o parent=eth0 \
  mymacvlan

# Container gets IP from physical network
docker run -d --network mymacvlan --name web nginx
```

## 🔍 Network Troubleshooting

### Diagnostic Commands

```bash
# Inspect container networking
docker inspect container_name | grep -A 20 NetworkSettings

# Check port mappings
docker port container_name

# Network connectivity test
docker exec container_name ping other_container
docker exec container_name nslookup other_container
docker exec container_name netstat -tlnp

# Check network interfaces
docker exec container_name ip addr show
docker exec container_name ip route show

# DNS resolution test
docker exec container_name nslookup google.com
docker exec container_name cat /etc/resolv.conf
```

### Common Network Issues

```bash
# Container can't reach other containers
# Check if they're on the same network
docker network inspect network_name

# Port not accessible from host
# Verify port mapping
docker ps
docker port container_name

# DNS resolution not working
# Check network DNS settings
docker network inspect network_name | grep -A 5 "IPAM"

# Network performance issues
# Use network namespaces
docker exec container_name iperf3 -s
docker exec other_container iperf3 -c container_name
```

## 📊 Network Monitoring

### Traffic Analysis

```bash
# Monitor network traffic
docker exec container_name tcpdump -i eth0

# Network statistics
docker exec container_name ss -tuln
docker exec container_name netstat -i

# Container network usage
docker stats --format "table {{.Container}}\t{{.NetIO}}"
```

### Network Performance

```bash
# Test network latency
docker exec container1 ping -c 10 container2

# Bandwidth testing
docker exec container1 iperf3 -s
docker exec container2 iperf3 -c container1

# DNS lookup performance
docker exec container_name time nslookup google.com
```

## 🎯 Best Practices

### Network Design

1. **Use custom networks** - Don't rely on default bridge
2. **Segment by function** - Frontend, backend, database networks
3. **Use internal networks** - For database and internal services
4. **Implement least privilege** - Only necessary network access
5. **Use service discovery** - Container names instead of IP addresses

### Security Considerations

```yaml
# Example secure network setup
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
    # No external ports

  db:
    image: postgres
    networks:
      - backend
    # No external access

networks:
  frontend:
    driver: bridge
  backend:
    driver: bridge
    internal: true  # Database network isolated
```

### Performance Optimization

```bash
# Use host networking for high-performance apps
docker run --network host high-performance-app

# Optimize bridge network settings
docker network create \
  --driver bridge \
  --opt com.docker.network.bridge.enable_icc=false \
  --opt com.docker.network.bridge.enable_ip_masquerade=true \
  optimized-bridge
```

## 🔧 Network Configuration Files

### Docker Daemon Network Settings

```json
// /etc/docker/daemon.json
{
  "bip": "172.17.0.1/16",
  "fixed-cidr": "172.17.0.0/16",
  "default-address-pools": [
    {
      "base": "172.80.0.0/12",
      "size": 24
    }
  ],
  "dns": ["8.8.8.8", "8.8.4.4"]
}
```

### Network Aliases in Compose

```yaml
version: '3.8'

services:
  web:
    image: nginx
    networks:
      frontend:
        aliases:
          - webserver
          - www
          - frontend-lb

networks:
  frontend:
    driver: bridge
```