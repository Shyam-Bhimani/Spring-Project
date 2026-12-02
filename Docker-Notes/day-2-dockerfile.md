# Day 2: Writing a Dockerfile & Containerizing Spring Boot

## 1. What is a Dockerfile?
A **Dockerfile** is a plain-text script containing step-by-step instructions that Docker reads to assemble an immutable **Docker Image**. Each instruction creates a new cached layer on top of the previous one.

## 2. Core Dockerfile Instructions

| Instruction | Purpose | Example |
| :--- | :--- | :--- |
| `FROM` | Sets the base image for subsequent instructions | `FROM eclipse-temurin:21-jre-alpine` |
| `WORKDIR` | Sets the working directory inside the container | `WORKDIR /app` |
| `COPY` | Copies files/folders from host into the image | `COPY target/*.jar app.jar` |
| `RUN` | Executes a command during image build time | `RUN apk add --no-cache curl` |
| `ENV` | Sets default environment variables inside the image | `ENV SPRING_PROFILES_ACTIVE=prod` |
| `EXPOSE` | Documents which port the container listens on at runtime | `EXPOSE 8080` |
| `ENTRYPOINT` | Defines the main executable that runs when the container starts | `ENTRYPOINT ["java", "-jar", "app.jar"]` |
| `CMD` | Provides default arguments to `ENTRYPOINT` (can be overridden) | `CMD ["--server.port=8080"]` |

## 3. Single-Stage vs. Multi-Stage Dockerfile

### Single-Stage Build (Requires pre-built JAR on host)
```dockerfile
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY target/loan-management-system-0.0.1-SNAPSHOT.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

### Multi-Stage Build (Builds JAR inside Docker — Production Best Practice)
```dockerfile
# Stage 1: Build the JAR using Maven
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn dependency:go-offline
COPY src ./src
RUN mvn clean package -DskipTests

# Stage 2: Run the JAR using a lightweight JRE
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

## 4. Essential Build & Run Commands
* **Build an image:** `docker build -t loan-app:1.0 .`
* **Ignore unnecessary files (`.dockerignore`):** Exclude `target/`, `.git/`, and `.env` so builds stay fast and secure.
* **Run with runtime environment variables:**
  ```bash
  docker run -d --name loan-container -p 8080:8080 \
    -e JWT_SECRET=your_base64_secret \
    -e SPRING_DATASOURCE_URL=jdbc:mysql://host.docker.internal:3306/loan_db \
    -e SPRING_DATASOURCE_USERNAME=root \
    -e SPRING_DATASOURCE_PASSWORD=secret \
    loan-app:1.0
  ```

## 5. Key Takeaways & Troubleshooting Notes
* Inside a container, `localhost` refers to the container itself—use `host.docker.internal` to reach services on the host machine.
* Every `docker run` creates a fresh container; environment variables from previous runs are not persisted.
* Avoid quotes inside `.env` files passed via `--env-file`, as Docker treats them as literal characters.
