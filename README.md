# EcaBookshop Config Server

Centralized configuration server for the EcaBookshop microservices architecture.

## Student Information
- **Student Name**: Induma Kaweeshvara
- **Student Number**: 241722023

## Repository Description
The Config Server provides centralized configuration management across the entire microservice ecosystem. It loads property and YAML files from its local resources classpath and serves them to other microservices on startup.

## Technology Stack
- **Framework**: Spring Boot
- **Infrastructure**: Spring Cloud Config Server
- **Build Tool**: Maven

## Setup / Getting Started Instructions
1. Build the application using Maven:
   ```bash
   mvn clean package -DskipTests
   ```
2. Run the application:
   ```bash
   java -jar target/config-server-1.0.0.jar
   ```
   The configuration server will start on port `9000`.
