---
name: docker-deployer
description: Deploy containerised applications to AWS, GCP, or Azure
version: 1.0.0
---

# Docker Deployer

Use this skill when the user wants to deploy a containerised application to a cloud provider.

## When to use this skill

Trigger this skill when the user mentions any of the following:
- Deploying to AWS ECS, GCP Cloud Run, or Azure Container Apps
- Building and pushing Docker images
- Writing or updating Dockerfiles
- Setting up Kubernetes deployments

## How to use this skill

### Step 1 — Assess the project

1. Identify the application type (Node.js, Python, Go, etc.)
2. Check if a Dockerfile already exists
3. Determine the target cloud provider
4. Identify any required environment variables

### Step 2 — Create or update the Dockerfile

Follow these best practices:
- Use an official base image appropriate to the language and version
- Use multi-stage builds to minimise image size
- Run as a non-root user
- Include a `.dockerignore` file

### Step 3 — Build and push the image

```bash
docker build -t <registry>/<image>:<tag> .
docker push <registry>/<image>:<tag>
```

### Step 4 — Deploy

Follow cloud-specific instructions based on the target provider.

## Important notes

- Always scan images for vulnerabilities before deploying to production
- Never hardcode secrets — use environment variables or a secrets manager
- Tag images with the git commit SHA for traceability
