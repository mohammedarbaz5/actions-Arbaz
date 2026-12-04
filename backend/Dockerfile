
# ==========================================
# Stage 1: Build the Spring Boot Application
# ==========================================

FROM maven:3.9-eclipse-temurin-21 AS builder

WORKDIR /app

# Copy Maven dependency configuration
COPY pom.xml ./

# Download Maven dependencies
RUN mvn -B dependency:go-offline

# Copy application source code
COPY src ./src

# Build the Spring Boot application
RUN mvn -B clean package -DskipTests


# ==========================================
# Stage 2: Production Runtime
# ==========================================

FROM eclipse-temurin:21-jre-alpine AS production

WORKDIR /app

# Create a non-root user and group
RUN addgroup -S spring && adduser -S spring -G spring

# Copy executable JAR from builder stage
COPY --from=builder --chown=spring:spring /app/target/todo-backend-0.0.1-SNAPSHOT.jar app.jar

# Run the application as a non-root user
USER spring

# Expose Spring Boot application port
EXPOSE 8080

# Start the Spring Boot application
ENTRYPOINT ["java", "-jar", "app.jar"]
