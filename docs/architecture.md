
# BonEmploi – System Architecture

## 1. Architecture Overview

BonEmploi follows a client-server architecture. The frontend communicates with the Go backend, which handles application logic, authentication, recruitment workflows and database operations.

## 2. System Architecture Diagram

```mermaid
flowchart TD
    U["Users"]
    C["Candidate Portal"]
    R["Recruiter Portal"]
    A["Admin Portal"]

    B["Go Backend API"]
    DB[("PostgreSQL Database")]
    M["Media Uploads"]

    U --> C
    U --> R
    U --> A

    C --> B
    R --> B
    A --> B

    B --> DB
    B --> M
```

## 3. Component Responsibilities

| Component | Responsibility |
|---|---|
| Frontend | User interface and interactions |
| Go Backend | Business logic and API handling |
| PostgreSQL | Persistent application data |
| Media Uploads | Uploaded application media |
| Candidate Portal | Job discovery and applications |
| Recruiter Portal | Company and recruitment management |
| Admin Portal | Platform administration |

## 4. Deployment Architecture

- Application packaged using Docker.
- Docker Compose supports container configuration.
- Application deployed using Render.
- PostgreSQL hosted using Render PostgreSQL.
- Environment variables manage deployment configuration.
- GitHub Actions performs automated CI validation.

## 5. CI/CD Workflow

The source repository uses GitHub Actions for automated backend and frontend validation.

The workflow includes:
- Source code checkout.
- Go formatting and testing.
- Backend build verification.
- Frontend validation.
- Docker-based application packaging.

