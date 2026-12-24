# Java Web Application Delivery — Maven, Docker, Helm & Kubernetes

![Type: DevOps reference](https://img.shields.io/badge/Type-DevOps%20reference-305B82?style=flat-square) ![Stack: Java](https://img.shields.io/badge/Stack-Java-475569?style=flat-square) ![Stack: Maven](https://img.shields.io/badge/Stack-Maven-475569?style=flat-square) ![Stack: Docker](https://img.shields.io/badge/Stack-Docker-475569?style=flat-square) ![Stack: Jenkins](https://img.shields.io/badge/Stack-Jenkins-475569?style=flat-square) ![Stack: Kubernetes](https://img.shields.io/badge/Stack-Kubernetes-475569?style=flat-square) ![Stack: Helm](https://img.shields.io/badge/Stack-Helm-475569?style=flat-square)

> A Java WAR application with Maven, a Tomcat Docker build, Jenkins pipeline examples, Kubernetes manifests and a Helm application chart.

## Why this repository exists

Demonstrates multiple packaging and deployment layers and how Kubernetes Services and Helm charts can standardize release configuration.

## Architecture / workflow

```mermaid
flowchart LR
    A[Java source] --> B[Maven WAR]
    B --> C[Docker image]
    C --> D[Helm or manifests]
    D --> E[Kubernetes]
    F[Jenkins] --> B
```

## Technology stack

- Java
- Maven
- Docker
- Jenkins
- Kubernetes
- Helm

## Repository guide

| File or directory | What it contains |
| :--- | :--- |
| [`src`](src) | Java web application |
| [`pom.xml`](pom.xml) | Maven packaging |
| [`Dockerfile`](Dockerfile) | Docker image definition |
| [`Jenkinsfile`](Jenkinsfile) | Jenkins pipeline |
| [`deployment.yml`](deployment.yml) | Kubernetes Deployment |
| [`service.yml`](service.yml) | Kubernetes Service |
| [`helmchart`](helmchart) | Helm source chart |
| [`index.yaml`](index.yaml) | Published chart index (historical) |

## Getting started

Use a compatible Java/Maven toolchain; review the legacy Tomcat image and pipeline credentials. Build and validate in a test environment:

```bash
mvn clean package
helm lint helmchart
helm template javawebapp helmchart
kubectl apply --dry-run=client -f deployment.yml -f service.yml
```

Before any real deployment, inspect the Dockerfile paths, build a controlled image, and supply the matching image in the manifests or Helm values.

## Status & limitations

Legacy dependencies and older pipeline examples are retained for reference. No deployment or build was executed during this documentation review.

## Attribution

Restored public fork of [java-web-app-docker](https://github.com/shivarajkonnur45/java-web-app-docker). Original commit history, upstream contributors, and any existing license remain intact. This README summarizes the checked-out materials; it does not claim sole authorship or production deployment.

---

[Repository directory and engineering profile](https://github.com/shivarajknr1997-hub)
