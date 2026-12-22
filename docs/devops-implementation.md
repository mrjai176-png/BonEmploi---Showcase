# BonEmploi – DevOps Implementation

## 1. Overview

BonEmploi follows DevOps practices to support application development, automated validation, containerization and deployment preparation.

The project is currently in the staging and testing phase, where application functionality, integrations and deployment workflows are being validated.

## 2. Continuous Integration – GitHub Actions

GitHub Actions is used to automate application validation through separate backend and frontend workflows.

### Backend CI Pipeline

- Checkout application source code.
- Configure the Go environment.
- Perform Go formatting checks.
- Execute backend unit tests.
- Build the Go application.

### Frontend CI Pipeline

- Configure the Node.js environment.
- Validate frontend HTML, CSS and JavaScript.
- Execute configured frontend checks.

## 3. Containerization – Docker

The Go backend is containerized using Docker.

Implementation includes:

- Multi-stage Docker builds.
- Separate build and runtime stages.
- Lightweight runtime image.
- Non-root application user.
- Reduced container privileges.
- Application port configuration.

## 4. Container Management – Docker Compose

Docker Compose is used to manage the application container configuration.

Implementation includes:

- Service configuration.
- Port mapping.
- Environment variable management.
- Persistent media storage.
- Container restart policies.
- Container security configurations.

## 5. Code Quality – SonarQube

SonarQube is incorporated into the development workflow for code quality analysis.

It supports:

- Static code analysis.
- Identification of potential code issues.
- Maintainability analysis.
- Code quality improvements.

## 6. Database – PostgreSQL

PostgreSQL is used as the primary relational database.

The application database schema has been configured and integrated with the backend.

Database connectivity is managed through environment-based configuration.

## 7. Deployment and Staging

The application has been deployed to a staging environment for validation and testing.

The staging phase focuses on:

- Application functionality verification.
- Backend and database integration testing.
- Container behaviour validation.
- Environment configuration checks.
- Media upload testing.
- Deployment workflow verification.

## 8. DevOps Workflow

The project incorporates the following DevOps tools and practices:

1. Git and GitHub – Version control.
2. GitHub Actions – Continuous integration.
3. Docker – Application containerization.
4. Docker Compose – Container management.
5. SonarQube – Code quality analysis.
6. PostgreSQL – Database management.

## 9. Key Learning Outcomes

- Implementing automated CI pipelines.
- Building multi-stage Docker images.
- Managing application containers.
- Configuring secure container environments.
- Integrating PostgreSQL with a Go backend.
- Managing environment-based configurations.
- Understanding staging and deployment validation workflows.
