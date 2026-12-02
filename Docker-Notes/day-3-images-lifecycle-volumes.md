# Day 3: Image Management, Container Lifecycle & Volumes

## 1. Docker Image Management
Docker images are read-only templates made of stacked layers.

| Command | Description |
| :--- | :--- |
| `docker images` | List all locally stored images |
| `docker pull <image>:<tag>` | Download an image from Docker Hub |
| `docker tag <src> <target>` | Tag an image for versioning or pushing to a registry |
| `docker push <repo>/<image>:<tag>` | Upload an image to Docker Hub / container registry |
| `docker rmi <image_id>` | Remove a local image |
| `docker image prune -a` | Remove all unused images to free disk space |

## 2. Container Lifecycle & Commands
A container transitions through distinct states: **Created ➔ Running ➔ Paused / Stopped ➔ Removed**.

| Command | Action |
| :--- | :--- |
| `docker create <image>` | Create a container without starting it |
| `docker start <container>` | Start an existing stopped container |
| `docker stop <container>` | Gracefully stop a running container (`SIGTERM`, then `SIGKILL`) |
| `docker restart <container>` | Restart a container |
| `docker pause` / `docker unpause` | Suspend/resume all processes inside a container |
| `docker rm <container>` | Delete a stopped container (`-f` forces removal while running) |
| `docker ps -a` | View all containers (running and stopped) |
| `docker logs -f <container>` | Stream live application logs |
| `docker exec -it <container> sh` | Open an interactive shell inside a running container |

## 3. Data Persistence with Volumes
By default, files written inside a container's writable layer are lost when the container is removed. **Volumes** persist data independently of the container lifecycle.

### Storage Types
1. **Named Volumes (Recommended for Databases):** Managed directly by Docker in its host storage directory (`/var/lib/docker/volumes/`).
2. **Bind Mounts (Recommended for Development):** Maps a specific host folder directly into the container (e.g., live code reload or config files).
3. **tmpfs Mounts:** Stored only in host memory (never written to disk; useful for sensitive temporary data).

### Volume Commands & Usage
* **Create a named volume:** `docker volume create mysql-data`
* **List volumes:** `docker volume ls`
* **Inspect volume details:** `docker volume inspect mysql-data`
* **Remove unused volumes:** `docker volume prune`

#### Example: Persisting MySQL Data with a Named Volume
```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=secret \
  -e MYSQL_DATABASE=loan_db \
  -v mysql-data:/var/lib/mysql \
  -p 3306:3306 \
  mysql:8.0
```

#### Example: Bind Mount Syntax
```bash
docker run -v /path/on/host:/path/in/container <image>
```
