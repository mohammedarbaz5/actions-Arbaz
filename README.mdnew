
# Todo Application — DevOps CI/CD Assessment

## Project Overview

A full-stack Todo application built using React, Spring Boot and PostgreSQL. This project demonstrates containerization, automated CI/CD pipelines, cloud deployment, environment-based configuration and persistent database management.

The frontend and backend are deployed independently on Vercel using GitHub Actions, with Neon PostgreSQL as the production database.

---

## Live Deployment URLs

| Service | Deployment URL |
|---|---|
| Frontend Application | [Launch Todo Application](https://actions-arbaz-frontend.vercel.app/) |
| Backend Application | [Spring Boot Backend](https://actions-arbaz-backend.vercel.app/) |
| Backend Health Check | [Actuator Health Check](https://actions-arbaz-backend.vercel.app/actuator/health) |
| Backend REST API | [Todo REST API](https://actions-arbaz-backend.vercel.app/api/todos) |
| GitHub Repository | [actions-Arbaz](https://github.com/mohammedarbaz5/actions-Arbaz) |
| GitHub Actions | [CI/CD Workflows](https://github.com/mohammedarbaz5/actions-Arbaz/actions) |

> The backend is a REST API and does not have a dedicated homepage. Use the health check or REST API endpoint to verify backend availability.

---

## Project Objectives

- Containerize frontend and backend applications independently.
- Configure a multi-container environment using Docker Compose.
- Implement independent GitHub Actions CI/CD pipelines.
- Automate application testing, building and deployment.
- Deploy frontend and backend applications on Vercel.
- Integrate Neon PostgreSQL for persistent cloud storage.
- Secure deployment credentials using GitHub Actions Secrets.
- Implement environment-based application configuration.
- Ensure independent frontend and backend deployments.

---

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React, TypeScript, Vite |
| Frontend Runtime | Node.js 24 |
| Backend | Spring Boot |
| Programming Language | Java 21 |
| Build Tool | Maven |
| Local Database | PostgreSQL 17 |
| Cloud Database | Neon PostgreSQL |
| Database Migration | Flyway |
| Web Server | Nginx |
| Containerization | Docker |
| Container Orchestration | Docker Compose |
| CI/CD | GitHub Actions |
| Cloud Deployment | Vercel |
| Version Control | Git and GitHub |

---

## System Architecture

### Production Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[React Frontend - Vercel]
    B --> C[Vercel API Rewrite]
    C --> D[Spring Boot Backend - Vercel]
    D --> E[(Neon PostgreSQL)]
```

### Local Docker Architecture

```mermaid
flowchart TD
    A[User Browser] --> B[Frontend Container - Port 3000]
    B --> C[Nginx Reverse Proxy]
    C --> D[Backend Container - Port 8080]
    D --> E[PostgreSQL Container - Port 5432]
    E --> F[(Persistent Docker Volume)]
```

### CI/CD Architecture

```mermaid
flowchart TD
    A[GitHub Repository] --> B[Frontend CI/CD]
    A --> C[Backend CI/CD]
    B --> D[Install Dependencies]
    D --> E[Lint and Build]
    E --> F[Docker Validation]
    F --> G[Vercel Frontend]
    C --> H[Maven Dependencies]
    H --> I[Tests and Build]
    I --> J[Docker Validation]
    J --> K[Vercel Backend]
    K --> L[(Neon PostgreSQL)]
```

---

## Repository Structure

```text
actions-Arbaz/
│
├── .github/
│   └── workflows/
│       ├── frontend-cicd.yml
│       └── backend-cicd.yml
│
├── frontend/
│   ├── src/
│   ├── Dockerfile
│   ├── nginx.conf
│   ├── package.json
│   ├── package-lock.json
│   ├── vite.config.ts
│   └── vercel.json
│
├── backend/
│   ├── src/
│   ├── Dockerfile
│   ├── pom.xml
│   └── vercel.json
│
├── compose.yaml
├── .gitignore
└── README.md
```

---

## Application Features

- Create new Todo tasks.
- View existing tasks.
- Edit Todo tasks.
- Mark tasks as completed.
- Delete Todo tasks.
- Store task information in PostgreSQL.
- Maintain data independently of application containers.
- Monitor backend availability using Spring Boot Actuator.

---

## Local Development Setup

### Prerequisites

Ensure the following tools are installed:

- Git
- Docker Desktop
- Docker Compose
- Visual Studio Code (optional)
- Node.js 24 (for development outside Docker)
- Java 21 and Maven (for development outside Docker)

### Step 1: Clone the Repository

```bash
git clone https://github.com/mohammedarbaz5/actions-Arbaz.git
```

Navigate to the project directory:

```bash
cd actions-Arbaz
```

### Step 2: Configure Environment Variables

Create a `.env` file in the root directory.

```env
DB_NAME=todo_app
DB_USERNAME=todo_app
DB_PASSWORD=replace_with_your_local_password
```

The `.env` file must not be committed to GitHub.

### Step 3: Build and Start Containers

```bash
docker compose up --build
```

To run the containers in detached mode:

```bash
docker compose up -d --build
```

### Step 4: Verify Running Containers

```bash
docker compose ps
```

### Step 5: Access the Local Application

| Service | URL |
|---|---|
| Frontend | http://localhost:3000 |
| Backend | http://localhost:8080 |
| Backend Health Check | http://localhost:8080/actuator/health |
| Todo REST API | http://localhost:8080/api/todos |

### Step 6: View Container Logs

```bash
docker compose logs frontend
```

```bash
docker compose logs backend
```

```bash
docker compose logs postgres
```

### Step 7: Stop Containers

```bash
docker compose down
```

The PostgreSQL named volume preserves database records when containers are stopped or recreated.

Avoid using `docker compose down -v` unless you intentionally want to delete the local database.

---

## Docker Configuration

### Frontend Dockerfile

The frontend uses a multi-stage Docker build.

- Node.js 24 Alpine for building the React application.
- npm for dependency installation.
- Vite for generating the production build.
- Nginx Alpine for serving static frontend files.
- Nginx reverse proxy for backend API communication.

### Backend Dockerfile

The backend uses a multi-stage Docker build.

- Maven with Eclipse Temurin Java 21 for application compilation.
- Spring Boot executable JAR packaging.
- Lightweight Java 21 runtime image.
- Non-root user for improved container security.
- Environment-based database and server configuration.

### Docker Compose

Docker Compose manages three services:

| Service | Purpose |
|---|---|
| frontend | React application served through Nginx |
| backend | Spring Boot REST API |
| postgres | PostgreSQL database |

Docker Compose also provides:

- Internal container networking.
- Service dependency management.
- PostgreSQL health checks.
- Persistent database volumes.
- Environment variable configuration.

---

## Environment Variables

### Backend Configuration

| Variable | Local Environment | Production Environment |
|---|---|---|
| DB_HOST | postgres | Neon database hostname |
| DB_PORT | 5432 | 5432 |
| DB_NAME | todo_app | neondb |
| DB_USERNAME | todo_app | neondb_owner |
| DB_PASSWORD | Local password | Neon database password |
| DB_SSL_MODE | disable | require |
| SERVER_ADDRESS | 0.0.0.0 | 0.0.0.0 |
| SERVER_PORT | 8080 | 8080 |
| PORT | Not required | 8080 |

Production environment variables are securely configured in the Vercel backend project settings.

Actual database credentials are not stored in the source code.

---

## GitHub Actions CI/CD

The project implements two independent CI/CD workflows:

```text
.github/workflows/frontend-cicd.yml
.github/workflows/backend-cicd.yml
```

Both workflows support:

- Push events on the main branch.
- Pull request validation.
- Manual workflow execution.
- Component-specific path filtering.
- Dependency caching.
- Automated application builds.
- Docker container validation.
- Conditional production deployment.

Production deployment occurs only after successful CI validation on the main branch and does not occur during pull request events.

---

## Frontend CI/CD Pipeline

Workflow file:

```text
.github/workflows/frontend-cicd.yml
```

### Continuous Integration

1. Checkout the GitHub repository.
2. Configure Node.js 24.
3. Restore npm dependency cache.
4. Install dependencies using npm ci.
5. Execute ESLint validation.
6. Execute tests if available.
7. Build the React production application.
8. Build the frontend Docker image.
9. Start and validate the Docker container.
10. Clean up Docker resources.

### Continuous Deployment

1. Verify successful CI validation.
2. Verify the main branch and deployment event.
3. Install Vercel CLI.
4. Authenticate using GitHub Actions Secrets.
5. Deploy the frontend application to Vercel.

### Frontend Production URL

https://actions-arbaz-frontend.vercel.app/

---

## Backend CI/CD Pipeline

Workflow file:

```text
.github/workflows/backend-cicd.yml
```

### Continuous Integration

1. Checkout the GitHub repository.
2. Initialize a temporary PostgreSQL service.
3. Configure Java 21.
4. Restore Maven dependency cache.
5. Resolve Maven dependencies.
6. Execute backend tests.
7. Build the Spring Boot application.
8. Build the backend Docker image.
9. Start the backend Docker container.
10. Validate the Actuator health endpoint.
11. Validate the Todo REST API.
12. Clean up Docker resources.

### Continuous Deployment

1. Verify successful CI validation.
2. Verify the main branch and deployment event.
3. Install Vercel CLI.
4. Authenticate using GitHub Actions Secrets.
5. Deploy the backend application to Vercel.

### Backend Production URL

https://actions-arbaz-backend.vercel.app/

### Backend Health Check

https://actions-arbaz-backend.vercel.app/actuator/health

---

## Independent Workflow Triggers

Both workflows use path-based filtering to ensure independent deployments.

| Repository Change | Frontend Pipeline | Backend Pipeline |
|---|---|---|
| Frontend source changes | Triggered | Not Triggered |
| Backend source changes | Not Triggered | Triggered |
| Frontend workflow changes | Triggered | Not Triggered |
| Backend workflow changes | Not Triggered | Triggered |
| Frontend and backend changes | Triggered | Triggered |
| README-only changes | Not Triggered | Not Triggered |
| Manual workflow execution | When selected | When selected |

This approach avoids unnecessary builds and deployments.

---

## GitHub Actions Secrets

The following repository secrets are configured for secure Vercel authentication.

Navigate to:

```text
GitHub Repository
  → Settings
  → Secrets and variables
  → Actions
  → Repository secrets
```

| Secret Name | Description |
|---|---|
| VERCEL_TOKEN | Vercel authentication token |
| VERCEL_ORG_ID | Vercel organization or team ID |
| VERCEL_FRONTEND_PROJECT_ID | Frontend project identifier |
| VERCEL_BACKEND_PROJECT_ID | Backend project identifier |

Sensitive credentials are never hardcoded inside workflow files.

---

## Vercel Deployment Configuration

Two separate Vercel projects are configured.

| Configuration | Frontend | Backend |
|---|---|---|
| Project Name | actions-arbaz-frontend | actions-arbaz-backend |
| Root Directory | frontend | backend |
| Framework Preset | Vite | Container |
| Deployment Method | GitHub Actions | GitHub Actions |
| Deployment Tool | Vercel CLI | Vercel CLI |

Automatic Git deployments are disabled using the respective `vercel.json` files.

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "git": {
    "deploymentEnabled": false
  }
}
```

This ensures production deployments are controlled through the configured CI/CD workflows.

---

## Frontend and Backend Communication

The React frontend communicates with the Spring Boot backend using relative API requests.

The frontend Vercel configuration contains an API rewrite:

```json
{
  "$schema": "https://openapi.vercel.sh/vercel.json",
  "git": {
    "deploymentEnabled": false
  },
  "rewrites": [
    {
      "source": "/api/:path*",
      "destination": "https://actions-arbaz-backend.vercel.app/api/:path*"
    }
  ]
}
```

This allows frontend API requests to be forwarded to the deployed backend.

For local Docker development, Nginx handles API request forwarding.

---

## CORS Configuration

The Spring Boot backend uses CORS configuration to allow requests from approved frontend origins.

Allowed origins:

```text
http://localhost:5173
http://localhost:3000
https://actions-arbaz-frontend.vercel.app
```

Allowed HTTP methods:

```text
GET
POST
PUT
PATCH
DELETE
OPTIONS
```

This configuration supports local development and production frontend communication.

---

## Cloud Database — Neon PostgreSQL

Neon PostgreSQL is used as the external production database.

### Benefits

- Persistent cloud database storage.
- Independent database lifecycle.
- Secure SSL-enabled connectivity.
- Environment-based credentials.
- Data availability across application redeployments.

The Spring Boot application connects to Neon using JDBC.

Flyway manages database schema migrations, while Hibernate validates the database schema.

---

## Database Persistence

### Local Environment

PostgreSQL uses a named Docker volume:

```text
postgres_data
```

This preserves database records across normal container restarts and application rebuilds.

### Production Environment

Neon PostgreSQL stores application data independently of the Vercel backend deployment.

Redeploying the frontend or backend does not inherently delete existing database records.

### Persistence Verification

1. Open the deployed frontend.
2. Create a Todo task.
3. Refresh the application.
4. Verify that the task remains available.
5. Redeploy the backend through GitHub Actions.
6. Verify that the existing task is still available.

---

## Application Health Monitoring

Spring Boot Actuator provides the backend health endpoint.

### Production Health Check

https://actions-arbaz-backend.vercel.app/actuator/health

Expected response:

```json
{
  "groups": [
    "liveness",
    "readiness"
  ],
  "status": "UP"
}
```

### Todo REST API

https://actions-arbaz-backend.vercel.app/api/todos

Expected response when the database contains no tasks:

```json
[]
```

---

## Security Practices

- Sensitive credentials stored in GitHub Actions Secrets.
- Production database credentials stored in Vercel environment variables.
- Environment files excluded from version control.
- Backend container runs as a non-root user.
- SSL-enabled production database connectivity.
- Explicit CORS origin configuration.
- Read-only repository permissions for CI/CD workflows.
- Production deployment restricted to successful validation.
- Temporary PostgreSQL database used for CI testing.
- Production data isolated from CI testing.

---

## Application Testing and Validation

The following checks can be used to demonstrate application functionality and assessment requirements.

| Test Case | Expected Result |
|---|---|
| Frontend availability | Application loads successfully |
| Backend health check | Status UP |
| Backend REST API | Returns JSON records |
| Create Todo task | Task is stored |
| Update Todo task | Task is updated |
| Complete Todo task | Task status changes |
| Delete Todo task | Task is removed |
| Browser refresh | Existing data remains |
| Backend redeployment | Database records remain |
| Frontend-only changes | Only frontend pipeline runs |
| Backend-only changes | Only backend pipeline runs |
| Pull request validation | CI runs without production deployment |

The frontend Docker smoke test validates container startup using a dummy backend. Full application integration is validated separately using the deployed frontend and backend.

---

## Troubleshooting

### Backend Startup Timeout

- Verify the PORT environment variable.
- Verify Spring Boot server configuration.
- Check Vercel runtime logs.
- Verify Neon PostgreSQL connectivity.

### 403 Invalid CORS Request

- Verify the allowed origins in WebConfig.
- Ensure the production frontend URL is included.
- Verify the allowed HTTP methods.

### Database Authentication Failure

- Verify the Neon database hostname.
- Verify database username and password.
- Ensure SSL mode is configured as require.

### GitHub Actions Workflow Not Triggering

- Verify the branch name.
- Verify workflow path filters.
- Check the GitHub Actions dashboard.
- Use manual workflow dispatch when required.

---

## Assessment Demonstration

The project demonstrates the following DevOps concepts:

- Multi-stage Docker builds.
- Multi-container application orchestration.
- Automated continuous integration.
- Automated continuous deployment.
- Independent application pipelines.
- Dependency caching.
- Container health validation.
- Cloud application hosting.
- Secure credential management.
- External database integration.
- Persistent database storage.
- Environment-based application configuration.

---

## Final Deployment Links

### Frontend Application

https://actions-arbaz-frontend.vercel.app/

### Backend Application

https://actions-arbaz-backend.vercel.app/

### Backend Health Check

https://actions-arbaz-backend.vercel.app/actuator/health

### Backend REST API

https://actions-arbaz-backend.vercel.app/api/todos

### GitHub Repository

https://github.com/mohammedarbaz5/actions-Arbaz

### GitHub Actions CI/CD

https://github.com/mohammedarbaz5/actions-Arbaz/actions

---

## Conclusion

This project demonstrates an end-to-end DevOps implementation for a full-stack Todo application using Docker, Docker Compose, GitHub Actions, Vercel and Neon PostgreSQL.

The independent CI/CD pipelines provide automated validation, container builds and controlled production deployments. The architecture supports maintainability, secure configuration, independent application deployment and persistent database storage.

---

## Author

**Arbaz**

DevOps CI/CD Assessment

GitHub: [mohammedarbaz5](https://github.com/mohammedarbaz5)

---
