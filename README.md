# Event Ticketing Platform

A Spring Boot 3 backend for event booking with Redis-backed seat holds, a strict booking state machine, idempotent Razorpay payments, and reliable async notifications via transactional outbox + Kafka.

## Tech Stack

- **Language & Framework:** Java 21, Spring Boot 3.4
- **Database & Migrations:** PostgreSQL 16, Spring Data JPA, Flyway
- **Caching & Holds:** Redis 7
- **Messaging:** Apache Kafka (KRaft)
- **Payments:** Razorpay (test mode)
- **Containers & CI:** Docker Compose, GitHub Actions

## Module Structure

```text
com.eventticketing
├── auth          # Registration, login, JWT, RBAC
├── events        # Events, venues, seat maps, search & caching
├── inventory     # Seat availability, Redis TTL holds, DB locking
├── booking       # Booking state machine, history, audit log
├── payment       # Razorpay orders, webhooks, idempotency, refunds
├── notification  # Transactional outbox, Kafka producers/consumers, DLQ
└── common        # Global exception handling, standard error responses
```

## Quick Start

### Prerequisites

- Java 21
- Docker & Docker Compose

### 1. Start Infrastructure

```bash
docker compose up -d
```

Starts PostgreSQL (`5432`), Redis (`6379`), and Kafka (`9092`).

### 2. Run the Application

```bash
./mvnw spring-boot:run
```

### 3. Verify Health

```bash
curl http://localhost:8080/health
# {"status":"UP"}
```

## Running Tests

```bash
./mvnw verify
```

## Architecture & Design

_See `docs/design.md` (to be added in Phase 2/8) for locking, idempotency, and outbox trade-offs._

## API Summary

_To be documented with OpenAPI/Swagger in Phase 7._

## Load Test Results

_To be recorded with k6 benchmarks in Phase 7._

## License

This project is licensed under the [MIT License](LICENSE).
