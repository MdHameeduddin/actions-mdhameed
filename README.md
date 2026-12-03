# React + Spring Boot CI/CD with GitHub Actions

A full-stack application featuring a React frontend, Spring Boot backend, and PostgreSQL database. The project uses Docker for containerization, GitHub Actions for automated CI/CD, and Vercel for deployment.

## 🚀 Live Deployment

| Component | URL |
|---|---|
| Frontend | https://actions-mdhameed-m9z2.vercel.app/ |
| Backend | https://actions-mdhameed-backend-luyu.vercel.app/ |
| Backend Health Check | https://actions-mdhameed-backend-luyu.vercel.app/actuator/health |

## 📌 Project Overview

This project demonstrates an end-to-end CI/CD implementation.

Key features:

- Containerized React frontend and Spring Boot backend.
- PostgreSQL database integration.
- Docker Compose for running the complete application locally.
- Independent frontend and backend GitHub Actions workflows.
- Automated testing and build validation.
- Docker image building and validation.
- Automated deployment to Vercel using Vercel CLI.
- Path-based workflow triggers.
- Secure management of credentials using GitHub Secrets.

## 🛠️ Technologies Used

- **Frontend:** React, Vite, TypeScript
- **Backend:** Java, Spring Boot, Maven
- **Database:** PostgreSQL
- **Containerization:** Docker, Docker Compose
- **CI/CD:** GitHub Actions
- **Deployment:** Vercel
- **Monitoring:** Spring Boot Actuator

## 📂 Repository Structure

```text
.
├── frontend/
│   ├── src/
│   ├── public/
│   ├── Dockerfile
│   └── vercel.json
│
├── backend/
│   ├── src/
│   ├── Dockerfile
│   └── vercel.json
│
├── .github/
│   └── workflows/
│       ├── frontend-cicd.yaml
│       └── backend-cicd.yaml
│
├── compose.yaml
└── README.md
```

## 🐳 Docker Setup

### Prerequisites

- Git
- Docker Desktop
- Docker Compose

### Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_NAME>
```

### Build and Run

Run the complete application using:

```bash
docker compose up --build
```

Run containers in detached mode:

```bash
docker compose up --build -d
```

Check running containers:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

Stop containers:

```bash
docker compose down
```

To remove containers along with persisted database volumes:

```bash
docker compose down -v
```

**Note:** Removing volumes deletes the persisted PostgreSQL data.

## ⚙️ CI/CD Pipeline Architecture

The project contains two independent GitHub Actions workflows.

### 1. Frontend CI/CD

Workflow file:

`.github/workflows/frontend-cicd.yaml`

Pipeline stages:

1. Checkout source code.
2. Set up Node.js.
3. Install dependencies.
4. Run available tests.
5. Build the React application.
6. Build and validate the frontend Docker image.
7. Deploy the frontend to Vercel using Vercel CLI.

### 2. Backend CI/CD

Workflow file:

`.github/workflows/backend-cicd.yaml`

Pipeline stages:

1. Checkout source code.
2. Set up Java.
3. Resolve Maven dependencies.
4. Run backend tests.
5. Build the Spring Boot application.
6. Build and validate the backend Docker image.
7. Deploy the backend to Vercel using Vercel CLI.

## 🔄 Workflow Triggers

Both workflows support:

- **Push:** Triggered by relevant changes pushed to the main branch.
- **Pull Request:** Runs build and test validations before merging.
- **Path Filtering:** Ensures frontend changes trigger the frontend workflow and backend changes trigger the backend workflow.
- **Manual Execution:** Supports `workflow_dispatch` for manually triggering workflows.

Deployment takes place only after successful build and test validations.

## ☁️ Vercel Deployment

The frontend and backend are deployed as separate Vercel projects.

Vercel automatic Git-based deployments are disabled.

All deployments are handled through custom GitHub Actions workflows using Vercel CLI.

Required GitHub Secrets:

| Secret | Purpose |
|---|---|
| `VERCEL_TOKEN` | Vercel authentication |
| `VERCEL_ORG_ID` | Vercel organization ID |
| Frontend Project ID | Frontend Vercel project |
| Backend Project ID | Backend Vercel project |

Use the exact secret names referenced in your workflow files.

Never expose deployment credentials in the repository.

## 🔐 Environment Variables

The backend requires PostgreSQL connection details.

Typical Spring Boot environment variables:

| Variable | Description |
|---|---|
| `SPRING_DATASOURCE_URL` | PostgreSQL JDBC connection URL |
| `SPRING_DATASOURCE_USERNAME` | Database username |
| `SPRING_DATASOURCE_PASSWORD` | Database password |

The frontend requires the backend API URL configured using the environment variable expected by the React application.

Production database credentials must be configured securely in Vercel project settings.

The deployed backend uses an external PostgreSQL database rather than the local Docker Compose database.

## ❤️ Backend Health Check

Spring Boot Actuator is used to monitor backend health.

Health endpoint:

https://actions-mdhameed-backend-luyu.vercel.app/actuator/health

A successful health check typically returns:

```json
{
  "status": "UP"
}
```

## 🧪 Verification

- [ ] Frontend is publicly accessible.
- [ ] Backend is publicly accessible.
- [ ] Backend health endpoint responds successfully.
- [ ] Frontend communicates with the backend.
- [ ] CORS is configured correctly.
- [ ] Docker Compose starts all required services.
- [ ] PostgreSQL data persists across container restarts.
- [ ] Frontend changes trigger only the frontend workflow.
- [ ] Backend changes trigger only the backend workflow.
- [ ] Pull requests trigger validation workflows.
- [ ] Failed builds prevent deployment.
- [ ] Manual workflow execution works.
- [ ] GitHub Secrets are used for sensitive credentials.

## 🎯 Learning Outcomes

Through this project, I gained practical experience in:

- Docker containerization.
- Dockerfile and Docker Compose configuration.
- Multi-service application deployment.
- GitHub Actions workflow creation.
- CI/CD pipeline automation.
- Path-based workflow execution.
- Automated build and test validation.
- Vercel CLI deployment.
- Environment variable and secret management.
- Backend health monitoring.

## 👨‍💻 Author

**Md Hameeduddin**
