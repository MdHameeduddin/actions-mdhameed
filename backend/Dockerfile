# --- Stage 1: Build the Spring Boot Application ---
# Using Maven with Java 21 to match your pom.xml properties
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

# Copy pom.xml first to cache dependencies (Docker best practice)
COPY pom.xml .
RUN mvn dependency:go-offline -B

# Copy source code and build the JAR, skipping tests for the Docker build
COPY src ./src
RUN mvn clean package -DskipTests -B

# --- Stage 2: Run the Application ---
# Using a lightweight JRE 21 image for the final runtime
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app

# Copy the built JAR from the build stage. 
# The wildcard (*) ensures it picks up the exact version name from your pom.xml (todo-backend-0.0.1-SNAPSHOT.jar)
COPY --from=build /app/target/*.jar app.jar

# Expose the default Spring Boot port
EXPOSE 8080

# Run the application
ENTRYPOINT ["java", "-jar", "app.jar"]