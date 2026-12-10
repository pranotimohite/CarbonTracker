# CarbonTracker

CarbonTracker is a Gradle-based microservices backend for tracking user activity and estimating carbon impact.
The project is organized into independent Spring Boot services behind an API gateway, with service discovery and shared internal libraries.

## Table of Contents

- [Overview](#overview)
- [Architecture](#architecture)
- [Repository Structure](#repository-structure)
- [Tech Stack](#tech-stack)
- [Prerequisites](#prerequisites)
- [Quick Start (Local)](#quick-start-local)
- [Run with Docker](#run-with-docker)
- [Configuration](#configuration)
- [Service Guide](#service-guide)
- [Development Workflow](#development-workflow)
- [Testing](#testing)
- [Troubleshooting](#troubleshooting)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)

## Overview

CarbonTracker is designed to support scalable backend operations for carbon-conscious activity tracking.
It follows a microservices architecture with domain-specific services and shared infrastructure modules.

Key goals:

- Decouple business domains into independently deployable services
- Centralize ingress through an API gateway
- Enable service registration and discovery
- Reuse shared logic via internal libraries
- Support local development and containerized deployment

## Architecture

High-level flow:

1. Client requests enter via API Gateway.
2. Gateway routes requests to target domain services.
3. Services register/discover through Discovery Service.
4. Authentication and shared security are handled by dedicated modules.
5. Optional infrastructure components can be started from compose configs.

Core runtime modules:

- `api-gateway-service` - external entry point and routing
- `discovery-service` - service registry/discovery
- `auth-service` - authentication/authorization domain
- `user-service` - user profile/domain management
- `activity-service` - activity tracking/business logic
- `ai-service` - AI-related processing endpoints
- `shared-security-lib` - reusable security components
- `common-library` - shared utility code

## Repository Structure

```text
CarbonTracker/
  activity-service/
  ai-service/
  api-gateway-service/
  auth-service/
  discovery-service/
  user-service/
  common-library/
  shared-security-lib/
  infrastructure/
  src/main/resources/
  build.gradle
  settings.gradle
  compose.yaml
```

Note: Additional folders such as `monolith-backup/` exist and may not be part of the active runtime path.

## Tech Stack

- Java + Spring Boot (multi-module Gradle project)
- Spring Cloud patterns for gateway/discovery
- Docker / Docker Compose for containerized runs
- Optional Kafka-oriented infrastructure in `infrastructure/docker-compose.kafka.yaml`

## Prerequisites

Install:

- JDK 17+
- Gradle wrapper (already included via `gradlew` and `gradlew.bat`)
- Docker Desktop (for containerized workflow)
- Git

Verify on Windows PowerShell:

```powershell
java -version
.\gradlew.bat -v
docker --version
docker compose version
```

## Quick Start (Local)

### 1) Clone and enter repository

```powershell
git clone <your-repo-url>
cd CarbonTracker
```

### 2) Build all modules

```powershell
.\gradlew.bat clean build
```

### 3) Start services (recommended order)

Start each in separate terminals:

1. `discovery-service`
2. `api-gateway-service`
3. `auth-service`
4. `user-service`
5. `activity-service`
6. `ai-service`

From the repo root:

```powershell
.\gradlew.bat :discovery-service:bootRun
.\gradlew.bat :api-gateway-service:bootRun
.\gradlew.bat :auth-service:bootRun
.\gradlew.bat :user-service:bootRun
.\gradlew.bat :activity-service:bootRun
.\gradlew.bat :ai-service:bootRun
```

### 4) Validate startup

- Watch each service terminal for successful startup logs
- Check runtime logs under `logs/` if configured
- Call gateway/health endpoints based on configured ports

## Run with Docker

If `compose.yaml` defines your application services:

```powershell
docker compose up --build
```

For Kafka-oriented infrastructure only:

```powershell
docker compose -f .\infrastructure\docker-compose.kafka.yaml up -d
```

Stop stack:

```powershell
docker compose down
```

## Configuration

Configuration is typically managed through Spring config files and environment variables.

Common places to review:

- `src/main/resources/`
- `<service>/src/main/resources/application.yml` or `.properties`
- `<service>/Dockerfile`
- `compose.yaml` and `infrastructure/docker-compose.kafka.yaml`

Common keys to look for (adapt to your implementation):

- `SERVER_PORT`
- `SPRING_PROFILES_ACTIVE`
- `EUREKA_CLIENT_SERVICEURL_DEFAULTZONE` (if Eureka is enabled)
- `SPRING_DATASOURCE_URL`, `SPRING_DATASOURCE_USERNAME`, `SPRING_DATASOURCE_PASSWORD`
- JWT/auth-related secret values
- Kafka broker/bootstrap settings

## Service Guide

Replace ports and endpoints below with values from each service config.

### Discovery Service

- Purpose: service registration/discovery
- Module: `discovery-service`

### API Gateway Service

- Purpose: central ingress and route forwarding
- Module: `api-gateway-service`

### Auth Service

- Purpose: login, token issuance/validation, auth flows
- Module: `auth-service`

### User Service

- Purpose: user data/profile operations
- Module: `user-service`

### Activity Service

- Purpose: activity ingestion and carbon-related logic
- Module: `activity-service`

### AI Service

- Purpose: AI-driven features and analysis endpoints
- Module: `ai-service`

## Development Workflow

Build a single module:

```powershell
.\gradlew.bat :user-service:build
```

Run module tests:

```powershell
.\gradlew.bat :activity-service:test
```

Build all modules without tests:

```powershell
.\gradlew.bat build -x test
```

Clean all build artifacts:

```powershell
.\gradlew.bat clean
```

## Testing

Run full test suite:

```powershell
.\gradlew.bat test
```

Run tests for specific service:

```powershell
.\gradlew.bat :auth-service:test
```

Reports are typically generated under each module at:

- `build/reports/tests/test/index.html`

## Troubleshooting

### Port already in use

- Change service port in service config
- Or stop the conflicting local process

### Service not discovered

- Ensure `discovery-service` starts first
- Verify discovery URL/environment settings
- Confirm local vs container networking is consistent

### Gateway routes failing

- Validate route predicates/URIs in gateway config
- Confirm target services are healthy and registered

### Docker build issues

```powershell
docker compose build --no-cache
```

### Gradle cache/dependency issues

```powershell
.\gradlew.bat --stop
.\gradlew.bat clean build --refresh-dependencies
```

## Security Notes

- Do not commit secrets, tokens, private keys, or production credentials
- Use environment variables or a secret manager for sensitive values
- Rotate JWT/signing secrets regularly
- Keep shared security logic centralized in `shared-security-lib`

## Roadmap

Potential next improvements:

- OpenAPI/Swagger documentation per service
- End-to-end integration profile using Docker Compose
- CI/CD pipeline for build, test, and deploy
- Distributed tracing and metrics dashboard
- Contract tests between gateway and downstream services

## Contributing

1. Create a feature branch.
2. Make changes with tests.
3. Run checks locally:

```powershell
.\gradlew.bat clean test
```

4. Open a pull request including purpose, scope, and validation details.

## License

Add your project license here (for example: MIT, Apache-2.0, or proprietary).
