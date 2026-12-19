# spring-boot-devops

Spring Boot application with a full CI/CD pipeline (Jenkins + Docker).

## Pipeline

Git → Jenkins → Build & Test Maven → Docker Build → Docker Push →
Déploiement MySQL → Déploiement backend-app → Vérification (docker ps / logs)

## Prerequisites

- Jenkins with Docker and Maven access
- Private Docker registry (Nexus) at localhost:5050
- Jenkins credentials: `registry-credentials`, `mysql-root-password`

## Containers

| Name        | Image                             | Port        |
| ----------- | --------------------------------- | ----------- |
| mysql       | mysql:8.0                         | 3306        |
| backend-app | localhost:5050/backend-app:latest | 8089 → 8080 |

## Run

Trigger the Jenkins job `spring-boot-cd` (Build Now).
Test 1
