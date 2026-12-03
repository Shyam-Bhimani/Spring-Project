# Day 4: Multi-Container Orchestration with Docker Compose

## 1. What is Docker Compose?
**Docker Compose** is a tool for defining and running multi-container applications using a single YAML configuration file (`compose.yaml`). Instead of running long `docker run` commands manually, Compose automatically creates a shared bridge network, manages volumes, injects environment variables, and starts services in the right dependency order.

## 2. Project Structure & Secrets Management
```text
Spring-Project/
├── .env              # Environment variables (NEVER commit to Git)
├── .gitignore        # Excludes .env, target/, etc.
├── Dockerfile        # Builds the Spring Boot application image
├── compose.yaml      # Defines app, PostgreSQL, and pgAdmin services
└── pom.xml           # Includes spring-boot-starter-data-jpa & postgresql driver
```

### `.env` Best Practices
* Store sensitive values (database passwords, JWT secret keys) in `.env` at the project root.
* **Do NOT wrap values in quotes** inside `.env`, as Docker passes quotes as literal characters.
* Always add `.env` to `.gitignore` so secrets are never pushed to version control.

```env
POSTGRES_DB=loan_db
POSTGRES_USER=postgres
POSTGRES_PASSWORD=postgres_secret

SPRING_DATASOURCE_URL=jdbc:postgresql://loan-postgres:5432/loan_db
SPRING_DATASOURCE_USERNAME=postgres
SPRING_DATASOURCE_PASSWORD=postgres_secret

JWT_SECRET=your_base64_secret_key
SPRING_JPA_HIBERNATE_DDL_AUTO=update
```

## 3. Complete `compose.yaml` Reference
```yaml
services:
  loan-postgres:
    image: postgres:16
    container_name: loan-postgres
    restart: unless-stopped
    environment:
      POSTGRES_DB: \${POSTGRES_DB}
      POSTGRES_USER: \${POSTGRES_USER}
      POSTGRES_PASSWORD: \${POSTGRES_PASSWORD}
    ports:
      - "5432:5432"
    volumes:
      - loan-postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U \"\[POSTGRES_USER\" -d \"\]POSTGRES_DB\""]
      interval: 10s
      timeout: 5s
      retries: 5
      start_period: 10s

  loan-app:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: loan-app
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      SERVER_PORT: 8080
      SPRING_DATASOURCE_URL: \${SPRING_DATASOURCE_URL}
      SPRING_DATASOURCE_USERNAME: \${SPRING_DATASOURCE_USERNAME}
      SPRING_DATASOURCE_PASSWORD: \${SPRING_DATASOURCE_PASSWORD}
      SPRING_JPA_HIBERNATE_DDL_AUTO: \${SPRING_JPA_HIBERNATE_DDL_AUTO}
      JWT_SECRET: \${JWT_SECRET}
    depends_on:
      loan-postgres:
        condition: service_healthy

  pgadmin:
    image: dpage/pgadmin4
    container_name: loan-pgadmin
    environment:
      PGADMIN_DEFAULT_EMAIL: admin@example.com
      PGADMIN_DEFAULT_PASSWORD: admin
    ports:
      - "5050:80"
    depends_on:
      - loan-postgres

volumes:
  loan-postgres-data:
```

## 4. Essential Docker Compose Commands

| Command | Purpose |
| :--- | :--- |
| `docker compose config` | Validate `compose.yaml` syntax and verify `.env` variable resolution |
| `docker compose up -d --build` | Build images and start all services in detached (background) mode |
| `docker compose up -d --force-recreate` | Recreate containers to pick up updated `.env` variables |
| `docker compose ps` | Check container status and health checks (`healthy`, `Up`, `Restarting`) |
| `docker compose logs -f loan-app` | Stream live logs for a specific service |
| `docker compose logs --tail=25 loan-app` | View the last 25 log lines to debug startup errors |
| `docker compose stop <service>` | Stop a container (useful for halting crash-restart loops) |
| `docker compose down` | Stop and remove containers & networks (**keeps named volumes/data**) |
| `docker compose down -v` | Stop containers and **delete named volumes** (wipes database data) |

## 5. Key Concepts & Troubleshooting Lessons Learned
1. **Service-to-Service Networking:** Inside a Compose network, containers communicate using their **service name** as the hostname (`jdbc:postgresql://loan-postgres:5432/loan_db`), never `localhost`.
2. **Health Checks (`condition: service_healthy`):** Using `depends_on` alone only waits for the container to start, not for PostgreSQL to finish initializing. Adding `pg_isready` ensures Spring Boot waits until the database is ready to accept connections.
3. **Explicit Environment Mapping:** Docker Compose uses `.env` to substitute `${VAR}` inside `compose.yaml`. Every variable needed by Spring Boot (including `JWT_SECRET`) must either be mapped under `environment:` or loaded via `env_file: - .env`.
4. **Driver Dependencies:** Switching from MySQL to PostgreSQL requires adding `org.postgresql:postgresql` to `pom.xml`, rebuilding the JAR (`mvn clean package -DskipTests`), and passing `--build` to `docker compose up`.
5. **Windows `localhost` vs `127.0.0.1`:** On Windows, `localhost` can occasionally resolve to IPv6 (`::1`) while Docker binds to IPv4. Using `http://127.0.0.1:5050` connects reliably to pgAdmin.
