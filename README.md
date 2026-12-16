# GUVI Project 02 – Deploy Your Code on Docker using Jenkins on AWS

## Project Overview

This project demonstrates an automated CI/CD pipeline for deploying a React-based Kanban Dashboard application using Docker, Jenkins, Docker Hub, and AWS EC2.

Whenever a developer pushes changes to the GitHub repository, Jenkins detects the changes through SCM polling, builds a Docker image, pushes it to Docker Hub, and deploys the latest version on the EC2 instance.

## Live Application

- **Application URL:** http://13.60.230.109
- **GitHub Repository:** https://github.com/Debjeet67/GUVI-Project-02-Docker-Jenkins
- **Docker Hub Repository:** https://hub.docker.com/r/debjeetsarkar661/kanban-dashboard

## Technology Stack

- React
- TypeScript
- Vite
- Docker
- Jenkins
- Docker Hub
- AWS EC2
- Nginx
- Git and GitHub
- Linux (Amazon Linux 2)

## CI/CD Architecture

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins SCM Polling
    |
    v
Checkout Source Code
    |
    v
Build Docker Image
    |
    v
Push Image to Docker Hub
    |
    v
Pull Latest Image on AWS EC2
    |
    v
Run Docker Container
    |
    v
Live Kanban Dashboard
```

## Docker Implementation

The application uses a multi-stage Docker build.

**Stage 1 – Build**
- Uses Node.js 22 Alpine.
- Installs dependencies using `npm ci`.
- Builds the React application using `npm run build`.

**Stage 2 – Production**
- Uses Nginx Alpine.
- Copies the production build from the builder stage.
- Runs Nginx on port 8080.
- Uses a non-root application user.
- Includes a Docker health check.

## Jenkins CI/CD Pipeline

The Jenkins pipeline contains the following stages:

1. **Checkout:** Retrieves the latest source code from GitHub.
2. **Build Docker Image:** Builds a versioned Docker image using the Jenkins build number.
3. **Push to Docker Hub:** Authenticates using Jenkins credentials and pushes versioned and latest tags.
4. **Deploy on EC2:** Pulls the latest image and deploys the application in a Docker container.

### Automated Trigger

Jenkins uses SCM polling with the following schedule:

```text
H/5 * * * *
```

This checks the GitHub repository approximately every five minutes for changes.

The automated pipeline was successfully tested by pushing a new commit to GitHub. Jenkins detected the SCM change, built and pushed Docker image version 3, and deployed the application successfully.

## AWS EC2 Deployment

The application is deployed on an AWS EC2 instance running Amazon Linux 2.

- Application port: 80
- Container port: 8080
- Container name: `kanban-dashboard`
- Restart policy: `unless-stopped`
- Memory limit: 256 MB
- CPU limit: 0.5 CPU

The application is served through Nginx inside the Docker container.

## Run Locally

Clone the repository:

```bash
git clone https://github.com/Debjeet67/GUVI-Project-02-Docker-Jenkins.git
cd GUVI-Project-02-Docker-Jenkins
```

Install dependencies and build:

```bash
npm ci
npm run build
```

Build the Docker image:

```bash
docker build -t kanban-dashboard .
```

Run the container:

```bash
docker run -d --name kanban-dashboard -p 8080:8080 kanban-dashboard
```

Open:

```text
http://localhost:8080
```

## Project Highlights

- Multi-stage Docker build for optimized production images.
- Non-root Docker container execution.
- Docker health checks.
- Docker image versioning using Jenkins build numbers.
- Docker Hub image registry integration.
- Automated CI/CD using Jenkins.
- GitHub SCM polling for automatic pipeline triggering.
- AWS EC2 deployment.
- Container resource limits and restart policy.

## Author

**Debjeet Sarkar**

GUVI DevOps Project – Project 02
