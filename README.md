# Dockerized Application with CI/CD Pipeline

![CI/CD](https://github.com/himanshukashyap-25/docker-cicd-project/actions/workflows/cicd.yml/badge.svg)
![Python](https://img.shields.io/badge/Python-3.12-blue)
![Docker](https://img.shields.io/badge/Docker-Enabled-2496ED)
![Tests](https://img.shields.io/badge/Tests-2%20Passed-brightgreen)

## Project Overview

A containerized Flask REST API with an automated CI/CD pipeline using Docker, GitHub Actions, and Docker Hub.

The project demonstrates automated testing, containerization, secure credential management, and continuous delivery.

## Architecture

```mermaid
graph TD
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Automated Testing]
    D --> E[Docker Image Build]
    E --> F[Docker Hub Registry]
    F --> G[Docker Container]
    G --> H[Flask REST API]
```

## Key Features

- Lightweight Docker image
- Automated application testing
- Continuous Integration and Delivery
- Automated Docker image publishing
- Secure credentials using GitHub Secrets
- Non-root container execution
- Gunicorn production-grade web server
- Application health monitoring endpoint

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Application development |
| Flask | REST API framework |
| Gunicorn | Application server |
| Docker | Containerization |
| Git | Version control |
| GitHub Actions | CI/CD automation |
| Docker Hub | Container registry |
| Ubuntu | Development environment |
| Unittest | Automated testing |

## Project Structure

```text
docker-cicd-project/
├── .github/
│   └── workflows/
│       └── cicd.yml
├── app.py
├── test_app.py
├── requirements.txt
├── Dockerfile
├── .gitignore
└── README.md
```

## Run Using Docker Hub

Pull the published image:

```bash
docker pull himanshu25kashyap/flask-cicd-app:latest
```

Run the container:

```bash
docker run -d --name flask-app -p 5000:5000 himanshu25kashyap/flask-cicd-app:latest
```

Access the application:

http://localhost:5000

## Build Locally

```bash
git clone https://github.com/himanshukashyap-25/docker-cicd-project.git
cd docker-cicd-project
docker build -t flask-cicd-app:1.0 .
docker run -d -p 5000:5000 flask-cicd-app:1.0
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Application information |
| GET | /health | Application health status |

## Automated Testing

```bash
pip install -r requirements.txt
python -m unittest -v
```

## CI/CD Workflow

1. Push source code to GitHub.
2. Initialize the GitHub Actions runner.
3. Install Python dependencies.
4. Execute automated tests.
5. Build the Docker image.
6. Authenticate with Docker Hub.
7. Publish the container image on pushes to main.

## Initial Pipeline Results

| Metric | Result |
|---|---|
| Pipeline Status | Success |
| Execution Time | 21 seconds |
| Automated Tests | 2/2 Passed |
| Compressed Image Size | 46.61 MB |
| Architecture | Linux/AMD64 |

## Security Practices

- Docker Hub access token stored in GitHub Secrets.
- Application runs as a non-root user.
- Sensitive environment files excluded using .gitignore.
- Dependencies pinned to specific versions.

## Project Scope

Continuous delivery is implemented through automated image publishing to Docker Hub. Automatic deployment to a live production server is outside the current scope.

## Docker Hub

https://hub.docker.com/r/himanshu25kashyap/flask-cicd-app

## Future Enhancements

- Kubernetes deployment
- Automated vulnerability scanning
- Cloud deployment
- Prometheus and Grafana monitoring

## Project Screenshots

### 1. Running Flask Application

![Running Application](project-screenshots/application.png)

### 2. Successful CI/CD Pipeline

![CI/CD Pipeline](project-screenshots/pipeline.png)

### 3. GitHub Actions Workflow History

![Workflow History](project-screenshots/pipeline-history.png)

### 4. Docker Hub Published Image

![Docker Hub Image](project-screenshots/dockerhub.png)

## Author

**Himanshu Kashyap**

GitHub: https://github.com/himanshukashyap-25
