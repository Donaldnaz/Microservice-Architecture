# Microservice Architecture

A small e-commerce microservices project that separates the application into independent services.

## Overview

The project demonstrates a microservices architecture with an Angular frontend, Node.js and Java backend services, Nginx routing, and separate databases.

## Architecture

```text
Client
  |
  v
Nginx API Gateway
  |
  +--> Angular Frontend
  +--> Mart Service (Node.js)
  +--> Books Service (Java)
             |
             +--> MySQL
             +--> MongoDB
```

- **Angular**: Customer-facing frontend.
- **Nginx**: API gateway and reverse proxy.
- **Mart Service**: Handles core application and user logic.
- **Books Service**: Manages the book catalog.
- **MySQL**: Stores transactional data such as users and orders.
- **MongoDB**: Stores flexible product catalog data.

## Branches

- [`main`](https://github.com/Donaldnaz/Microservice-Architecture/tree/main) — the repository overview and core microservices project.
- [`microservice-docker`](https://github.com/Donaldnaz/Microservice-Architecture/tree/microservice-docker) — the Docker Compose implementation of the microservices application.
- [`support-ticket-system`](https://github.com/Donaldnaz/Microservice-Architecture/tree/support-ticket-system) — the Kubernetes deployment for the support ticket system.

The `support-ticket-system` branch contains a Helm chart that deploys the ticket API, notification service, and frontend into an AWS EKS cluster. It also includes HPAs, a cluster autoscaler configuration, separate frontend/backend namespaces, Amazon RDS PostgreSQL, and an AWS Application Load Balancer.

### Support Ticket System Architecture

![Support Ticket System AWS EKS architecture](support-ticket-system-architecture.jpeg)

## Tech Stack

- Angular
- Node.js
- Java / Spring
- Nginx
- Docker and Docker Compose
- MySQL
- MongoDB

## Getting Started

Application source code and Docker Compose configuration are not currently included in this repository. Once they are available, the project can be run with Docker Compose.

```bash
docker compose up --build
```
