# 🎬 CineBook — Movie Ticket Booking System

A production-grade full-stack movie ticket booking system built with microservices architecture.

---

## Overview

| Layer    | Stack                                                            |
| -------- | ---------------------------------------------------------------- |
| Backend  | Node.js 20, TypeScript, Express, Kafka, RabbitMQ, MongoDB, Redis |
| Frontend | React 19, TypeScript, Vite 8, Tailwind CSS v4, Shadcn/ui         |
| Tests    | 179 tests — 147 backend + 32 frontend                            |
| API Docs | Swagger UI at `http://localhost:3000/api-docs`                   |

---

## Repository Structure

```
cinebook/
├── backend/                      # 6 Node.js microservices + API Gateway
│   ├── services/
│   │   ├── api-gateway/          # JWT auth, rate limiting, circuit breaker
│   │   ├── user-service/         # Registration, login, JWT, refresh tokens
│   │   ├── booking-service/      # Seat reservation, OCC, expiry worker
│   │   ├── show-service/         # Movies, theatres, shows, seat layouts
│   │   ├── payment-service/      # Razorpay integration, refunds
│   │   └── notification-service/ # RabbitMQ consumer, email, SMS
│   ├── scripts/                  # Database seed script
│   ├── infra/                    # Docker Compose infrastructure
│   └── docs/                     # Architecture, ADRs, API reference
└── frontend/                     # React 19 + Vite frontend
    └── src/
        ├── pages/                # Auth, movies, booking, admin pages
        ├── components/           # UI components + seat grid
        ├── api/                  # Axios API clients
        └── store/                # Zustand auth store
```

---

## Quick Start

### Prerequisites

- Node.js 20+
- Docker Desktop

### 1. Clone

```bash
git clone https://github.com/jaspreet9273/cinebook.git
cd cinebook
```

### 2. Start infrastructure

```bash
docker compose -f backend/infra/docker-compose.infra.yml up -d
# Starts MongoDB, Redis, Kafka, Zookeeper, RabbitMQ
# Wait ~30s for Kafka to initialize
```

### 3. Start backend

```bash
cd backend
npm install
npm run dev
# API Gateway → http://localhost:3000
# Swagger UI  → http://localhost:3000/api-docs
```

### 4. Start frontend

Open a new terminal:

```bash
cd frontend
npm install
npm run dev
# Frontend → http://localhost:5173
```

### 5. Seed the database

Open a new terminal:

```bash
cd backend
npm run seed

# Promote admin role
mongosh cinebook --eval 'db.users.updateOne({email:"admin@cinebook.dev"},{$set:{role:"admin"}})'

# Run again to create movies, theatres and shows
npm run seed
```

### 6. Optional: Kafka UI + RabbitMQ UI

- Kafka UI → http://localhost:8080
- RabbitMQ → http://localhost:15672 — admin / password

---

## Test Credentials

| Role  | Email                 | Password  |
| ----- | --------------------- | --------- |
| Admin | admin@cinebook.dev    | Admin1234 |
| User  | jaspreet@cinebook.dev | User1234  |
| User  | test@cinebook.dev     | User1234  |

---

## Key Production Features

| Feature                    | Implementation                                                             |
| -------------------------- | -------------------------------------------------------------------------- |
| **Idempotency**            | Client UUID v4 `idempotencyKey` — exact-once booking on retry              |
| **Distributed Locking**    | Redis `SET NX EX` + Lua atomic release — prevents race on seat reservation |
| **Optimistic Concurrency** | `seatVersion` field on Show — detects concurrent seat updates              |
| **Circuit Breaker**        | Per-service in API Gateway — closed/open/half-open with auto-recovery      |
| **Kafka At-Least-Once**    | Idempotent producer + manual offset commit after processing                |
| **RabbitMQ DLQ**           | Dead letter queue after 3 failed notification retries                      |
| **Graceful Shutdown**      | SIGTERM drains worker → Kafka → RabbitMQ → Redis → MongoDB                 |
| **JWT Blacklist**          | Redis stores revoked tokens on logout                                      |
| **Refresh Token Rotation** | Token reuse detected → entire family invalidated                           |
| **Rate Limiting**          | Per-endpoint — auth: 10/15min, bookings: 20/5min                           |
| **Razorpay Integration**   | Order creation, HMAC signature verify (timing-safe), webhook, refunds      |
| **Seat Hold Expiry**       | Worker runs every 60s — releases seats from unpaid bookings                |
| **Swagger UI**             | Full OpenAPI 3.0 spec — try-it-out at `/api-docs`                          |

---

## Test Coverage

### Backend — 147 tests

```bash
cd backend
npm run test:all
```

| Service                | Tests |
| ---------------------- | ----- |
| `user-service`         | 35    |
| `booking-service`      | 10    |
| `show-service`         | 57    |
| `payment-service`      | 28    |
| `notification-service` | 17    |

### Frontend — 32 tests

```bash
cd frontend
npm test
```

| File                  | Tests |
| --------------------- | ----- |
| `useDebounce.test.ts` | 4     |
| `auth.store.test.ts`  | 12    |
| `MoviesPage.test.tsx` | 16    |

---

## Infrastructure Commands

```bash
# Start
docker compose -f backend/infra/docker-compose.infra.yml up -d

# Stop (keeps data)
docker compose -f backend/infra/docker-compose.infra.yml down

# Wipe everything
docker compose -f backend/infra/docker-compose.infra.yml down -v

# Check status
docker compose -f backend/infra/docker-compose.infra.yml ps

# Stream logs
docker compose -f backend/infra/docker-compose.infra.yml logs -f
```

## Service Ports

| Service         | Port  |
| --------------- | ----- |
| API Gateway     | 3000  |
| Booking Service | 3001  |
| Payment Service | 3002  |
| Show Service    | 3003  |
| User Service    | 3004  |
| Frontend        | 5173  |
| MongoDB         | 27017 |
| Redis           | 6379  |
| Kafka           | 9092  |
| Kafka UI        | 8080  |
| RabbitMQ        | 5672  |
| RabbitMQ UI     | 15672 |

---

## Documentation

| Document                                                             | Description                                                 |
| -------------------------------------------------------------------- | ----------------------------------------------------------- |
| [Backend README](backend/README.md)                                  | Full backend docs — architecture, API reference, deployment |
| [Frontend README](frontend/README.md)                                | Frontend docs — pages, components, test coverage            |
| [Development Guide](DEVELOPMENT.md)                                  | Running services independently, individual commands         |
| [Getting Started](backend/docs/getting-started.md)                   | Detailed local setup guide                                  |
| [Efficiency & Resilience](backend/docs/efficiency-and-resilience.md) | Failure scenarios and performance                           |
| [ADR-001](backend/docs/adr/001-why-microservices.md)                 | Why microservices                                           |
| [ADR-002](backend/docs/adr/002-why-kafka-and-rabbitmq.md)            | Why Kafka + RabbitMQ                                        |
| [ADR-003](backend/docs/adr/003-why-mongodb.md)                       | Why MongoDB                                                 |
| [ADR-004](backend/docs/adr/004-idempotency-strategy.md)              | Idempotency strategy                                        |

---

## Free Hosting (Portfolio)

| Service      | Free Tier                                                     |
| ------------ | ------------------------------------------------------------- |
| **MongoDB**  | [Atlas](https://www.mongodb.com/atlas) — 512MB free           |
| **Redis**    | [Upstash](https://upstash.com) — 10K req/day free             |
| **Kafka**    | [Upstash Kafka](https://upstash.com/kafka) — 10K msg/day free |
| **RabbitMQ** | [CloudAMQP](https://www.cloudamqp.com) — 1M msg/month free    |
| **Backend**  | [Railway](https://railway.app) — $5/month free credit         |
| **Frontend** | [Vercel](https://vercel.com) — free tier                      |
| **Email**    | [Resend](https://resend.com) — 3000 emails/month free         |

---

## Author

**Jaspreet Singh** — jaspreet9273@gmail.com

[github.com/jaspreet9273/cinebook](https://github.com/jaspreet9273/cinebook)
