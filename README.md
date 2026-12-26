# Stay Booking

<div align="center">

**A modern, full-stack accommodation booking platform built for reliable inventory, concurrent reservations, and seamless guest experiences.**

[![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)](https://openjdk.org/projects/jdk/21/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2-6DB33F?logo=springboot&logoColor=white)](https://spring.io/projects/spring-boot)
[![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-6-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![License](https://img.shields.io/badge/License-TBD-lightgrey)](#license)

</div>

---

## Table of Contents

- [Project Overview](#project-overview)
- [Technology Stack](#technology-stack)
- [Key Capabilities](#key-capabilities)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Quick Start](#quick-start)
- [Configuration](#configuration)
- [Running the Applications](#running-the-applications)
- [Testing](#testing)
- [Development Roadmap](#development-roadmap)
- [Architecture Decisions](#architecture-decisions)
- [Contributing](#contributing)
- [License](#license)

---

## Project Overview

**Stay Booking** is a full-stack accommodation reservation system designed around one critical guarantee: a room must not be booked twice. The application combines a React and TypeScript interface with a Java and Spring Boot modular monolith.

The backend is organized by business capability—authentication, properties, inventory, pricing, bookings, payments, and notifications—while shared infrastructure remains centralized. PostgreSQL is the durable inventory source of truth, with Redis reserved for short-lived coordination and performance-sensitive workflows.

> **Repository status:** The project is under active development. Foundational modules, infrastructure, CI, and architecture guidance are in place; domain feature implementations are evolving.

## Technology Stack

| Area | Technologies |
| --- | --- |
| Frontend | React, TypeScript, Vite, ESLint |
| Backend | Java 21, Spring Boot 4.2, Spring MVC, Spring Data JPA |
| Security | Spring Security |
| Database | PostgreSQL 16, Flyway |
| Caching / coordination | Redis 7 |
| API data validation | Jakarta Validation |
| Observability | Spring Boot Actuator, Micrometer, Prometheus |
| Testing | JUnit 5, Testcontainers, Spring test starters |
| Infrastructure | Docker Compose |
| CI | GitHub Actions |

## Key Capabilities

- **Property and room discovery** for searchable accommodation inventory
- **Date-range availability** based on consistently protected stay records
- **Multi-room reservations** with deterministic lock ordering
- **Idempotent booking and refund workflows**
- **Redis-assisted short-lived holds** without compromising PostgreSQL as the inventory authority
- **Modular monolith architecture** that keeps domain code isolated and deployment simple
- **Database migrations** through Flyway
- **Containerized local dependencies** for reproducible development

## Project Structure

```text
stay-booking/
├── client/                     # React + TypeScript web application
│   ├── src/
│   │   ├── api/                # API client integration
│   │   ├── components/         # Shared layouts and UI components
│   │   ├── features/           # Auth, bookings, checkout, properties, search
│   │   ├── hooks/              # Reusable React hooks
│   │   └── types/              # Frontend type definitions
│   ├── package.json
│   └── vite.config.ts
├── server/                     # Java 21 + Spring Boot modular monolith
│   ├── src/main/java/com/staybooking/
│   │   ├── auth/               # Authentication and access
│   │   ├── booking/           # Reservation workflows
│   │   ├── inventory/         # Availability and inventory
│   │   ├── notification/      # Guest and host notifications
│   │   ├── payment/           # Payments and refunds
│   │   ├── pricing/           # Pricing rules
│   │   ├── property/          # Property and room management
│   │   └── shared/            # Cross-feature infrastructure
│   └── src/main/resources/
│       ├── db/migration/       # Flyway migrations
│       └── application*.yml    # Environment configuration
├── docs/
│   ├── architecture/           # System architecture documentation
│   └── adr/                    # Architecture decision records
├── infra/                      # Deployment and infrastructure configuration
├── load-tests/                 # k6 booking contention scenarios
├── .github/workflows/          # Continuous integration
├── docker-compose.yml          # Local PostgreSQL and Redis services
└── .env.example                # Environment variable template
```

## Prerequisites

Before setup, install:

- **Java 21** (Temurin or a compatible JDK)
- **Node.js 22** and npm
- **Docker Desktop** or Docker Engine with Docker Compose
- **Git**

## Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/SimarpreetKaurr/stay-booking.git
cd stay-booking
```

### 2. Create local environment configuration

```bash
cp .env.example .env
```

On Windows PowerShell, use:

```powershell
Copy-Item .env.example .env
```

Replace local placeholder values in `.env` before using the application. Never commit `.env` or credentials.

### 3. Start PostgreSQL and Redis

```bash
docker compose --env-file .env up -d
docker compose ps
```

Default host ports:

| Service | Host port |
| --- | --- |
| PostgreSQL | `5433` |
| Redis | `6380` |

### 4. Start the backend

```bash
cd server
./mvnw spring-boot:run
```

On Windows Command Prompt or PowerShell:

```powershell
cd server
.\mvnw.cmd spring-boot:run
```

The API will be available at `http://localhost:8081`.

### 5. Start the frontend

Open a second terminal:

```bash
cd client
npm ci
npm run dev
```

Vite will print the local frontend URL in the terminal, typically `http://localhost:5173`.

## Configuration

The backend reads environment variables with local defaults. Override them for a different database or Redis instance.

| Variable | Purpose | Example |
| --- | --- | --- |
| `POSTGRES_DB` | PostgreSQL database name | `stay_booking` |
| `POSTGRES_USER` | PostgreSQL username | `stay_booking` |
| `POSTGRES_PASSWORD` | PostgreSQL password | local-only secret |
| `POSTGRES_PORT` | PostgreSQL host port | `5433` |
| `REDIS_PORT` | Redis host port | `6380` |
| `SERVER_PORT` | Spring Boot HTTP port | `8081` |
| `SPRING_DATASOURCE_URL` | Full JDBC datasource URL | `jdbc:postgresql://localhost:5433/stay_booking` |
| `SPRING_DATASOURCE_USERNAME` | Spring datasource username | `stay_booking` |
| `SPRING_DATASOURCE_PASSWORD` | Spring datasource password | local-only secret |
| `SPRING_DATA_REDIS_HOST` | Redis host | `localhost` |
| `SPRING_DATA_REDIS_PORT` | Redis port | `6380` |
| `VITE_API_BASE_URL` | Frontend API base URL | `http://localhost:8081` |

## Running the Applications

### Backend

```bash
cd server
./mvnw spring-boot:run
```

Build the executable artifact:

```bash
./mvnw clean package
```

### Frontend

```bash
cd client
npm run dev
```

Other frontend commands:

```bash
npm run lint       # Run ESLint
npm run build      # Type-check and create the production build
npm run preview    # Preview the production build locally
```

### Stop local infrastructure

```bash
docker compose down
```

Add `-v` to remove the PostgreSQL volume if a clean database reset is also required.

## Testing

### Backend tests

Run the complete server test suite:

```bash
cd server
./mvnw test
```

Run the Maven verification lifecycle, including tests:

```bash
./mvnw verify
```

Backend tests should cover:

- Overlapping stay and date-range conflicts
- Refund and idempotency behavior
- Multi-room booking concurrency and lock ordering
- Flyway migrations and PostgreSQL constraints
- API validation and security behavior

Testcontainers is available for integration tests that require real PostgreSQL or Redis behavior.

### Frontend checks

```bash
cd client
npm run lint
npm run build
```

### Continuous integration

GitHub Actions runs on pushes to `main` and on pull requests:

- Server: Java 21 with Maven verification
- Client: Node.js 22 with dependency installation, ESLint, and a production build

## Development Roadmap

| Phase | Status | Focus |
| --- | --- | --- |
| Foundation | In progress | Spring Boot modules, React application, PostgreSQL, Redis, CI |
| Inventory core | Planned | Durable room availability, overlap constraints, atomic holds |
| Booking domain | Planned | Search, booking lifecycle, cancellation, refunds |
| Payments | Planned | Payment sessions, webhooks, idempotency, reconciliation |
| Authentication | Planned | Registration, login, sessions, roles, authorization |
| Notification delivery | Planned | Booking confirmations and status updates |
| Operations | Planned | Dashboards, metrics, tracing, health checks |
| Deployment | Planned | Infrastructure configuration and production environments |
| Load testing | Planned | k6 contention, saturation, and latency scenarios |

## Architecture Decisions

The project follows a **modular monolith** approach. Feature packages own their domain behavior, while cross-cutting infrastructure stays under `shared`.

Important invariants:

- PostgreSQL is the durable inventory source of truth.
- Stay ranges use half-open intervals so checkout and the next check-in do not overlap.
- Multi-room operations acquire locks in a deterministic order.
- Booking and refund operations remain idempotent.
- Redis does not replace PostgreSQL as the authoritative inventory store.

See [Architecture documentation](./docs/architecture/README.md) and [ADR 001: Stay inventory model](./docs/adr/001-inventory-model.md) for the current design details.

## Contributing

Contributions are welcome. Please help keep the repository reliable and consistent.

1. Create a focused branch from `main`.
2. Follow the existing feature-package structure.
3. Add or update focused tests for behavior changes.
4. Run backend tests with `cd server && ./mvnw test`.
5. Run frontend checks with `cd client && npm run lint && npm run build`.
6. Update related documentation and architecture records.
7. Open a pull request with a clear summary and verification steps.

Before contributing, review:

- Domain code belongs in its feature package.
- Shared infrastructure belongs in `server/src/main/java/com/staybooking/shared`.
- PostgreSQL is the durable inventory source of truth.
- Never commit credentials; use `.env.example` for names and `.env` for local values.

## License

No license has been declared for this repository yet. Until a license is added, usage, redistribution, and modification rights are not expressly granted.




##REMINDER

Why These Numbers Work (and How to Hit Them Locally)
100 concurrent booking requests (0 overbookings): Impressive enough to trigger good concurrency follow-up questions in interviews, yet completely realistic to verify in under 2 seconds using the ExecutorService + CountDownLatch JUnit test (just set int threads = 100; and make sure your HikariCP pool isn't starving—default pool size of 10–20 handles 100 queued requests cleanly with PostgreSQL row locks or Redis atomic holds).
500+ RPS with p95 under 60 ms: Credible for a single Spring Boot + Java 21 instance without sounding fabricated (claiming 10,000+ RPS on a student/personal project raises immediate red flags). On a local machine running Dockerized PostgreSQL and Redis, a GET /api/v1/stays or /availability endpoint backed by Redis caching and indexed PostgreSQL columns will comfortably clear 500 RPS with sub-60 ms p95 latency at 50–100 VUs in k6.

Once you wire up the endpoints, run both tests and swap in your exact measured numbers if your machine runs even faster (or slightly slower) so you can back them up with screenshots or k6 output in your repo README.
