
# BonEmploi – DevOps CI/CD Pipeline

## Pipeline Overview

```mermaid
flowchart TD
    A["Developer"]
    B["Git Repository"]
    C["GitHub Actions"]

    D["Backend CI"]
    E["Frontend CI"]

    F["Go Formatting, Tests & Build"]
    G["Frontend Validation"]

    H["Docker Image Build"]
    I["Container Validation"]
    J["Staging Environment"]

    K["SonarQube"]
    
    A --> B
    B --> C

    C --> D
    C --> E

    D --> F
    E --> G

    F --> H
    H --> I
    I --> J

    F -.-> K
```

## Pipeline Stages

### 1. Source Control
Developers maintain application changes using Git and GitHub.

### 2. Continuous Integration
GitHub Actions executes separate backend and frontend validation workflows.

### 3. Backend Validation
- Go formatting checks
- Backend unit tests
- Application build

### 4. Frontend Validation
- HTML validation
- CSS validation
- JavaScript checks

### 5. Containerization
Docker packages the application into a container image.

### 6. Container Validation
The container configuration and application runtime are verified.

### 7. Staging
The application is deployed to a staging environment for functional and integration testing.

### 8. Code Quality
SonarQube is used for code quality analysis.

## Current Project Status

BonEmploi is currently undergoing staging and testing. Production release is not being claimed.

# BonEmploi – DevOps CI/CD Pipeline

## Pipeline Overview

```mermaid
flowchart TD
    A["Developer"]
    B["Git Repository"]
    C["GitHub Actions"]

    D["Backend CI"]
    E["Frontend CI"]

    F["Go Formatting, Tests & Build"]
    G["Frontend Validation"]

    H["Docker Image Build"]
    I["Container Validation"]
    J["Staging Environment"]

    K["SonarQube"]
    
    A --> B
    B --> C

    C --> D
    C --> E

    D --> F
    E --> G

    F --> H
    H --> I
    I --> J

    F -.-> K
```

## Pipeline Stages

### 1. Source Control
Developers maintain application changes using Git and GitHub.

### 2. Continuous Integration
GitHub Actions executes separate backend and frontend validation workflows.

### 3. Backend Validation
- Go formatting checks
- Backend unit tests
- Application build

### 4. Frontend Validation
- HTML validation
- CSS validation
- JavaScript checks

### 5. Containerization
Docker packages the application into a container image.

### 6. Container Validation
The container configuration and application runtime are verified.

### 7. Staging
The application is deployed to a staging environment for functional and integration testing.

### 8. Code Quality
SonarQube is used for code quality analysis.

## Current Project Status

BonEmploi is currently undergoing staging and testing. Production release is not being claimed.

