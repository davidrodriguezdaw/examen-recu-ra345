# AWS Deployment with Docker & CI/CD

Spring Boot REST API deployed on AWS EC2 with Docker Compose and PostgreSQL,
using a GitHub Actions pipeline that builds, tests and publishes the Docker
image to GitHub Container Registry (ghcr.io).

> The base application was provided by my teacher; my work covers the
> deployment, containerization and CI/CD.

## Stack
AWS EC2 · Docker · Docker Compose · GitHub Actions · PostgreSQL · Maven · Linux

## Pipeline
1. Push to `main` → build and run tests with Maven
2. Build Docker image
3. Publish image to ghcr.io

## Installation
1. Copy `.env.example` to `.env` and fill in the database values
2. `docker compose up -d`
3. API available at `http://<server-ip>:8080/gobierno/miembros`
