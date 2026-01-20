# Java Bank App - Docker Setup Guide

A complete step-by-step guide to containerize and deploy a Java Spring Boot banking application with MySQL using Docker and Docker Compose.

## Table of Contents
1. [Prerequisites](#prerequisites)
2. [Project Structure](#project-structure)
3. [Step-by-Step Setup](#step-by-step-setup)
4. [File Creation](#file-creation)
5. [Verification](#verification)
6. [Deployment](#deployment)
7. [Troubleshooting](#troubleshooting)
8. [Common Commands](#common-commands)

---

## Prerequisites

Before starting, ensure you have:

- **Docker Desktop** installed and running ([Download here](https://www.docker.com/products/docker-desktop))
- **Java Spring Boot application** with Maven (pom.xml)
- **MySQL Connector** dependency in pom.xml:
  ```xml
  <dependency>
      <groupId>com.mysql</groupId>
      <artifactId>mysql-connector-j</artifactId>
  </dependency>
  ```
- **Git** (optional, for version control)
- **Command line** (PowerShell on Windows, Terminal on Mac/Linux)

---

## Project Structure

Your project should look like this:

```
Java-Bank-App/
├── src/
│   ├── main/
│   │   ├── java/com/example/bankapp/
│   │   │   └── BankappApplication.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
├── pom.xml
├── mvnw
├── mvnw.cmd
├── Dockerfile                    ← Create this
├── docker-compose.yml            ← Create this
├── .dockerignore                 ← Create this
└── README.md
```

---

## Step-by-Step Setup

### Step 1: Clone or Navigate to Your Repository

```bash
# If cloning for first time
git clone <repository-url>
cd Java-Bank-App

# If already cloned, fetch the correct branch
git branch -a
git checkout -b end origin/end    # or your desired branch
```

### Step 2: Create Dockerfile

Create a new file named `Dockerfile` in your project root:

```dockerfile
# Build stage
FROM maven:3.9.6-eclipse-temurin-17-alpine AS builder
WORKDIR /app
COPY pom.xml .
COPY src ./src
RUN mvn clean package -DskipTests

# Runtime stage
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=builder /app/target/bankapp-0.0.1-SNAPSHOT.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]
```

**What this does:**
- **Stage 1 (builder):** Compiles your Java app with Maven
- **Stage 2 (runtime):** Only includes JRE, drops build tools
- **Result:** Optimized image (~200MB instead of 500MB+)

### Step 3: Create docker-compose.yml

Create a new file named `docker-compose.yml` in your project root:

```yaml
services:
  mysql:
    image: mysql:8.0
    container_name: bankapp-mysql
    environment:
      MYSQL_ROOT_PASSWORD: Test@123
      MYSQL_DATABASE: bankappdb
    ports:
      - "3306:3306"
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - bankapp-network

  bankapp:
    build: .
    container_name: bankapp
    environment:
      SPRING_DATASOURCE_URL: jdbc:mysql://mysql:3306/bankappdb?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
      SPRING_DATASOURCE_USERNAME: root
      SPRING_DATASOURCE_PASSWORD: Test@123
      SPRING_JPA_HIBERNATE_DDL_AUTO: update
    ports:
      - "8080:8080"
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - bankapp-network

volumes:
  mysql_data:

networks:
  bankapp-network:
    driver: bridge
```

**What this does:**
- **MySQL service:** Database container with persistent volume
- **BankApp service:** Java application container
- **Health checks:** Ensures MySQL is ready before app starts
- **Networking:** Allows containers to communicate
- **Volumes:** Persists database data across restarts

### Step 4: Create .dockerignore

Create a new file named `.dockerignore` in your project root:

```
target/
.git
.gitignore
.mvn
*.md
.DS_Store
node_modules/
```

**What this does:**
- Excludes unnecessary files from Docker image
- Reduces build time and image size

### Step 5: Update application.properties

Modify `src/main/resources/application.properties`:

```properties
spring.application.name=bankapp

# MySQL Database configuration (supports environment variables)
spring.datasource.url=${SPRING_DATASOURCE_URL:jdbc:mysql://localhost:3306/bankappdb?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true}
spring.datasource.username=${SPRING_DATASOURCE_USERNAME:root}
spring.datasource.password=${SPRING_DATASOURCE_PASSWORD:Test@123}
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

# JPA & Hibernate configuration
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQLDialect
spring.jpa.show-sql=true
```

**Key changes:**
- `${SPRING_DATASOURCE_URL:...}` - Environment variable with default value
- `allowPublicKeyRetrieval=true` - Fixes MySQL 8 authentication
- Uses `MySQLDialect` not `MySQL8Dialect`

---

## File Creation

### Summary of Files to Create

| File | Location | Purpose |
|------|----------|---------|
| Dockerfile | Project root | Container image definition |
| docker-compose.yml | Project root | Orchestrates app + MySQL |
| .dockerignore | Project root | Excludes unnecessary files |
| (modify) application.properties | src/main/resources/ | Environment variable support |

---

## Verification

Before running docker-compose, verify:

```bash
# Check file exists
ls Dockerfile
ls docker-compose.yml
ls .dockerignore

# Check application.properties has environment variables
cat src/main/resources/application.properties | grep SPRING_DATASOURCE

# Verify pom.xml has MySQL connector
cat pom.xml | grep mysql-connector
```

---

## Deployment

### First Time: Build and Start Everything

```powershell
# Navigate to project directory
cd D:\Inteview\CICD_local\BankApp\Java-Bank-App

# Build images and start containers
docker-compose up -d --build

# Wait 15 seconds for MySQL to initialize
Start-Sleep -Seconds 15

# Check if running
docker ps
```

**Expected output:**
```
CONTAINER ID   IMAGE                              COMMAND                  STATUS
abc123         java-bank-app-bankapp:latest      "java -jar app.jar"      Up 2 seconds
def456         mysql:8.0                         "docker-entrypoint..."   Up 3 seconds (healthy)
```

### View Logs

```powershell
# Follow logs in real-time
docker-compose logs -f bankapp

# View only MySQL logs
docker-compose logs -f mysql

# View logs from specific time
docker-compose logs --since 10m
```

**Success signs in logs:**
```
bankapp  | Tomcat initialized with port 8080 (http)
bankapp  | HikariPool-1 - Starting...
bankapp  | Root WebApplicationContext: initialization completed
bankapp  | Started BankappApplication
```

### Access the Application

Open your browser and go to:
```
http://localhost:8080
```

**Database connection:**
```
Host: localhost
Port: 3306
Username: root
Password: Test@123
Database: bankappdb
```

---

## Troubleshooting

### Issue 1: MySQL Not Starting

```bash
# Check MySQL logs
docker-compose logs mysql

# Solution: Increase wait time
Start-Sleep -Seconds 30

# Check if volume is corrupted
docker volume ls
docker volume rm java-bank-app_mysql_data

# Start fresh
docker-compose down -v
docker-compose up -d --build
```

### Issue 2: App Can't Connect to Database

**Error:** `Communications link failure` or `Access denied`

**Solution:**
1. Verify credentials match in both places:
   - `docker-compose.yml`: `MYSQL_ROOT_PASSWORD: Test@123`
   - `application.properties`: `spring.datasource.password=Test@123`

2. Verify database name matches:
   - `docker-compose.yml`: `MYSQL_DATABASE: bankappdb`
   - Connection URL: `jdbc:mysql://mysql:3306/bankappdb`

3. Clean restart:
   ```powershell
   docker-compose down -v
   docker-compose up -d --build
   ```

### Issue 3: Port Already in Use

**Error:** `Port 8080 is already in use`

**Solution:**
```bash
# Option 1: Stop the process using the port
netstat -ano | findstr :8080
taskkill /PID <PID> /F

# Option 2: Use different port in docker-compose.yml
# Change: "8080:8080" to "9090:8080"
```

### Issue 4: Docker Image Build Fails

**Error:** `failed to solve with frontend dockerfile.v0`

**Solution:**
```bash
# Check Dockerfile syntax
docker build -t test:latest .

# Verify pom.xml is in project root
ls pom.xml

# Check src folder exists
ls src/

# Clean Docker cache and rebuild
docker system prune -a
docker-compose up -d --build --no-cache
```

---

## Common Commands

### Container Management

```bash
# Start containers
docker-compose up -d --build

# Stop containers
docker-compose down

# Stop and remove data
docker-compose down -v

# Restart containers
docker-compose restart

# View running containers
docker ps

# View all containers (including stopped)
docker ps -a
```

### Logs and Debugging

```bash
# View live logs
docker-compose logs -f

# View logs from specific service
docker-compose logs -f bankapp
docker-compose logs -f mysql

# View last 50 lines
docker-compose logs --tail 50

# View logs from last 10 minutes
docker-compose logs --since 10m
```

### Database Access

```bash
# Connect to MySQL
docker exec -it bankapp-mysql mysql -u root -p
# Enter password: Test@123

# Run SQL query
docker exec -it bankapp-mysql mysql -u root -p -e "SELECT * FROM information_schema.TABLES WHERE TABLE_SCHEMA = 'bankappdb';"
```

### Cleaning Up

```bash
# Remove all stopped containers
docker container prune

# Remove unused images
docker image prune

# Remove unused volumes
docker volume prune

# Remove everything (careful!)
docker system prune -a

# Remove specific volume
docker volume rm java-bank-app_mysql_data
```

---

## Environment Variables

### How to Override Credentials

Instead of modifying docker-compose.yml, you can pass environment variables:

```bash
# Method 1: Command line
docker-compose up -d -e SPRING_DATASOURCE_PASSWORD=newpassword

# Method 2: Create .env file
echo "MYSQL_ROOT_PASSWORD=newpassword" > .env
echo "SPRING_DATASOURCE_PASSWORD=newpassword" >> .env
docker-compose up -d

# Method 3: Update docker-compose.yml directly
```

### Available Variables

```yaml
# MySQL
MYSQL_ROOT_PASSWORD=Test@123
MYSQL_DATABASE=bankappdb

# Spring Boot
SPRING_DATASOURCE_URL=jdbc:mysql://mysql:3306/bankappdb?useSSL=false&serverTimezone=UTC&allowPublicKeyRetrieval=true
SPRING_DATASOURCE_USERNAME=root
SPRING_DATASOURCE_PASSWORD=Test@123
SPRING_JPA_HIBERNATE_DDL_AUTO=update
```

---

## Production Checklist

Before deploying to production:

- [ ] Use strong passwords (not Test@123)
- [ ] Don't run as root user
- [ ] Enable SSL for database connections
- [ ] Set up automated backups
- [ ] Configure health checks
- [ ] Set resource limits (CPU, memory)
- [ ] Enable logging and monitoring
- [ ] Use secrets management
- [ ] Set up CI/CD pipeline
- [ ] Document deployment process

---

## Quick Start Template

```bash
# 1. Clone repository
git clone <url>
cd Java-Bank-App

# 2. Create Docker files (copy from above)
# - Dockerfile
# - docker-compose.yml
# - .dockerignore

# 3. Update application.properties with environment variables

# 4. Build and deploy
docker-compose up -d --build

# 5. Verify
docker ps
docker-compose logs -f bankapp

# 6. Access app
# Browser: http://localhost:8080
```

---

## Interview Explanation

**One Paragraph:**
I containerized a Java Spring Boot banking application by creating a Dockerfile with a multi-stage build to optimize the image size, then used Docker Compose to orchestrate both the app and MySQL database in separate containers with automatic networking and health checks. I configured environment variables in the Spring Boot application to support flexible database credentials across different environments, fixed MySQL 8 authentication issues by adding `allowPublicKeyRetrieval=true`, and set up a persistent named volume for database data so it survives container restarts. The result was a production-ready, fully containerized solution that deploys with a single command (`docker-compose up -d --build`), making the application portable and consistent across development, testing, and production environments.

---

## Additional Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
- [Spring Boot Docker Guide](https://spring.io/guides/gs/spring-boot-docker/)
- [MySQL Docker Hub](https://hub.docker.com/_/mysql)
- [Java Docker Best Practices](https://docs.docker.com/language/java/)

---

## Support

For issues or questions:

1. Check [Troubleshooting](#troubleshooting) section
2. View logs: `docker-compose logs -f`
3. Verify file contents match examples above
4. Ensure Docker Desktop is running
5. Check Docker version: `docker --version`

---

## License

This setup guide is provided as-is for educational and development purposes.

---

**Last Updated:** January 20, 2026  
**Status:** Production Ready  
**Java Version:** 17  
**Spring Boot Version:** 3.3.3  
**MySQL Version:** 8.0
