# Development Guide

Running backend and frontend independently.

---

## Infrastructure (run first)

From the repo root:

```bash
docker compose -f backend/infra/docker-compose.infra.yml up -d
# Wait ~30s for Kafka to initialize
```

Stop containers (keeps data):

```bash
docker compose -f backend/infra/docker-compose.infra.yml down
```

Wipe everything:

```bash
docker compose -f backend/infra/docker-compose.infra.yml down -v
```

Check status:

```bash
docker compose -f backend/infra/docker-compose.infra.yml ps
```

| Service     | URL                                       |
| ----------- | ----------------------------------------- |
| MongoDB     | localhost:27017                           |
| Redis       | localhost:6379                            |
| Kafka       | localhost:9092                            |
| Kafka UI    | http://localhost:8080                     |
| RabbitMQ    | localhost:5672                            |
| RabbitMQ UI | http://localhost:15672 → admin / password |

---

## Backend

```bash
cd backend
npm install
npm run dev
```

Individual services:

```bash
npm run dev:gateway       # API Gateway    → http://localhost:3000
npm run dev:user          # User Service   → http://localhost:3004
npm run dev:show          # Show Service   → http://localhost:3003
npm run dev:booking       # Booking Service → http://localhost:3001
npm run dev:payment       # Payment Service → http://localhost:3002
npm run dev:notification  # Notification Service
```

API docs → http://localhost:3000/api-docs

---

## Frontend

Requires backend running on port 3000.

```bash
cd frontend
npm install
npm run dev
# Opens → http://localhost:5173
```

---

## Tests

```bash
# Backend
cd backend
npm run test:all
npm run test:user
npm run test:booking
npm run test:show
npm run test:payment
npm run test:notification

# Frontend
cd frontend
npm test
npm run test:watch
npm run test:ui
```

---

## Seeding

```bash
cd backend

npm run seed

# Promote admin after first run
mongosh cinebook --eval 'db.users.updateOne({email:"admin@cinebook.dev"},{$set:{role:"admin"}})'

# Run again to create movies, theatres, shows
npm run seed

# Wipe and reseed
npm run seed:clean
```

| Role  | Email                 | Password  |
| ----- | --------------------- | --------- |
| Admin | admin@cinebook.dev    | Admin1234 |
| User  | jaspreet@cinebook.dev | User1234  |
| User  | test@cinebook.dev     | User1234  |
