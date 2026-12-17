# 💬 InnoSistemas — Feedback & Comments Service

**Event-driven Spring Boot microservice that lets professors give feedback on student projects, tasks and deliverables, with real-time notifications over RabbitMQ and WebSocket (STOMP).**

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square&logo=rabbitmq&logoColor=white)
![WebSocket](https://img.shields.io/badge/WebSocket-STOMP-010101?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Dev_Containers-2496ED?style=flat-square&logo=docker&logoColor=white)

## Overview

Part of **InnoSistemas**, an academic platform for managing team projects, split into microservices:

| Service | Responsibility |
|---|---|
| [InnoSistemas-Backend](https://github.com/JuanCOD001116/InnoSistemas-Backend) | Authentication, users, roles and projects |
| **Feedback & Comments** (this repo) | Feedback and comment threads on projects, tasks and deliverables, plus real-time notifications |

## Architecture

```mermaid
flowchart LR
    C[Client] -- REST + JWT --> API[Feedback API<br/>Spring Boot]
    API --> DB[(PostgreSQL)]
    API -- publish event --> X{{RabbitMQ exchange}}
    X --> Q[Notification queues]
    Q --> WS[WebSocket / STOMP broker]
    WS -- push --> C
```

- **REST API** for feedback and comments, secured with **Spring Security + JWT** and role-based authorization (professor / student).
- **Event-driven notifications:** each new feedback or comment is published to a **RabbitMQ** exchange; consumers forward it to subscribed clients over **WebSocket (STOMP)**, scoped per project, task and deliverable, so producers and consumers stay decoupled.
- **Audit trail** of actions and denied access attempts.
- **PDF reports** per student and per team.
- **OpenAPI/Swagger** documentation and a reproducible environment with **Dev Containers** and Docker Compose.

## Tech stack

Java 21 · Spring Boot 3 · Spring Security · JWT · Spring Data JPA · PostgreSQL · Flyway · RabbitMQ · WebSocket (STOMP) · OpenAPI · Docker Compose · Dev Containers

## Getting started

The service lives in [`retroalimentación-comentarios/`](retroalimentaci%C3%B3n-comentarios). Open the repo in the provided Dev Container (or start PostgreSQL and RabbitMQ yourself) and run:

```bash
cd retroalimentación-comentarios
./mvnw spring-boot:run
```

Step-by-step guides (in Spanish) are included in the service folder: execution guide, RabbitMQ/WebSocket configuration, API examples and test scenarios.
