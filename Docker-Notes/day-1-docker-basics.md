# Day 1: Docker Fundamentals & Container Lifecycle

## 1. Why Containerization?
- Solves the *"it works on my machine"* problem by packaging application code together with its dependencies, libraries, and runtime configurations.
- Ensures consistent behavior across local development, testing, and production environments.

## 2. Containers vs. Virtual Machines (VMs)
- **Virtual Machines:** Virtualize hardware and run a full Guest OS per VM (heavy, GBs in size, slow boot).
- **Containers:** Share the host OS kernel and isolate processes (lightweight, MBs in size, starts in seconds).

## 3. Docker Architecture
- **Docker Client (`docker`):** CLI tool used to send commands.
- **Docker Daemon (`dockerd`):** Background service managing images, containers, networks, and storage.
- **Docker Registry:** Repository for storing and distributing container images (e.g., Docker Hub).

## 4. Key Commands Practiced
- `docker info` — Verify Docker installation and system details.
- `docker pull nginx:alpine` — Download lightweight Nginx image.
- `docker run -d --name loan-nginx -p 8080:80 nginx:alpine` — Run container in detached mode with port mapping.
- `docker ps` / `docker ps -a` — List running / all containers.
- `docker stop` / `start` / `restart loan-nginx` — Manage container lifecycle.
- `docker logs loan-nginx` — View container stdout/stderr logs.
- `docker inspect loan-nginx` — View detailed JSON metadata.
- `docker exec -it loan-nginx sh` — Access interactive shell inside a running container.
- `docker rm` / `docker rmi` — Remove stopped containers and local images.


docker run -e SPRING_DATASOURCE_URL="jdbc:mysql://host.docker.internal:3306/springDemo" -e SPRING_DATASOURCE_U
SERNAME="root" -e SPRING_DATASOURCE_PASSWORD="root" -e JWT_SECRET="+UH8s3m3hykxnKC8u5hUkDqaZMjUsE5dg+4gFq50M2g=" -p 8080:8080 loan-api:1.0