# Event Booking & Ticketing Platform

A locally runnable full-stack event ticketing application. Users can discover events, choose seats from a seat map, temporarily hold seats, and complete a simulated payment. Organizers can create events and manage their seats.

> **Development status:** This repository is intended to be run and extended locally. It does not depend on a hosted frontend, hosted API, or live deployment. Payments are simulated; no real money is charged.

## Technology

| Layer | Technologies |
|---|---|
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, TanStack Query, Zustand, React Hook Form, Zod, Vitest |
| Backend | Python, Django 5.2, Django REST Framework, Celery |
| Data and background work | PostgreSQL 16, Redis 7 |
| Local environment | Docker Compose; Node.js/npm for frontend development |

## Features

- Browse upcoming events and view event details.
- Inspect seat availability and select a specific seat.
- Place a temporary 10-minute booking hold.
- View bookings, countdowns, and cancel eligible unpaid bookings.
- Use the simulated payment flow.
- Create and manage events as an organizer, including bulk seat creation.
- English and Arabic interface with right-to-left layout support.

## Run locally

### Prerequisites

- Docker Desktop (with Docker Compose) or Docker Engine + Compose plugin.
- Node.js and npm compatible with the frontend dependencies.
- Git (optional, but recommended for ongoing development).

### 1. Start backend services

Run these commands from the repository root:

```bash
cp .env.example .env
docker compose up --build -d
```

The first build downloads the backend, PostgreSQL, and Redis images and installs Python dependencies. It can take a while depending on your connection.

Apply database migrations and create an admin account:

```bash
docker compose exec web python manage.py migrate
docker compose exec web python manage.py createsuperuser
```

Backend endpoints:

- API: `http://localhost:8000/api/`
- API schema / Swagger UI: `http://localhost:8000/api/docs/`
- Django admin: `http://localhost:8000/admin/`

### 2. Start the frontend

Open a second terminal:

```bash
cd frontend
cp .env.example .env
npm ci
npm run dev
```

Open `http://localhost:5173` in your browser. The frontend uses the Vite development proxy to forward `/api` requests to the local backend. Keep this setting in `frontend/.env`:

```env
VITE_API_BASE_URL=/api
```

If you change backend or frontend environment variables, restart the relevant service/dev server.

### 3. Optional demo data

To add sample events and seats:

```bash
docker compose exec web python scripts/seed_demo.py
```

The seed command is additive. Review the script before running it against any database containing data you care about.

### 4. Stop the local environment

```bash
docker compose down
```

To also delete the PostgreSQL data volume (this permanently removes the local database contents):

```bash
docker compose down -v
```

Do not run the second command unless you intentionally want to reset the database.

## Useful development commands

### Backend

```bash
docker compose logs -f web worker beat
docker compose exec web python manage.py check
docker compose exec web pytest
```

### Frontend

```bash
cd frontend
npm run lint
npm run typecheck
npm run test
npm run build
```

### Run backend commands inside the container

```bash
docker compose exec web python manage.py shell
```

## Architecture overview

```mermaid
flowchart LR
    Browser[React frontend<br/>localhost:5173] --> API[Django REST API<br/>localhost:8000]
    API --> DB[(PostgreSQL)]
    API --> Redis[(Redis)]
    API --> Queue[Celery task queue]
    Queue --> Worker[Celery worker]
    Beat[Celery beat] --> Queue
    Worker --> DB
```

## Booking correctness

Seat booking is the central consistency problem: concurrent requests must not create multiple active bookings for the same seat. The backend uses two safeguards:

1. A database transaction and `select_for_update()` row lock serialize booking attempts for the same seat.
2. A PostgreSQL conditional unique constraint prevents more than one active (`pending` or `confirmed`) booking for a seat, even if application-level logic fails.

The booking service contains the business rules; API views expose those operations. Payment callbacks are signed and processed idempotently. These behaviors should be preserved and covered by tests when extending the application.

## Repository structure

```text
.
├── config/          # Django project settings, URLs, Celery configuration
├── events/          # Events, seats, booking rules and API
├── payments/        # Payment models, gateway abstraction and webhook handling
├── users/           # User model and authentication-related API
├── frontend/        # React + TypeScript application
├── scripts/         # Local seed and maintenance utilities
├── docs/            # API schema and screenshots
├── tests/           # Backend test suite
├── docker-compose.yml
└── requirements*.txt
```

## API overview

The main API areas are:

- `/api/events/` for event discovery and event operations.
- `/api/bookings/` for booking and attendee booking history.
- `/api/payments/` for simulated payment operations and the payment webhook.
- `/api/health/` for a backend health check.

Use the locally running Swagger UI at `http://localhost:8000/api/docs/` for the current endpoint definitions. The generated OpenAPI document is in [`docs/openapi.json`](docs/openapi.json).

## Payment disclaimer

The payment integration is a simulator, not a real payment processor. The test card `4242 4242 4242 4242` succeeds; other card numbers are declined. Do not enter real payment information. Refund-required states are not automatically refunded by this application.

## Development notes

- Keep secrets in the root `.env` file. Never commit it.
- `VITE_*` variables are bundled into browser code and must never contain secrets.
- PostgreSQL data is stored in the Docker volume named `pgdata` and survives `docker compose down`.
- Seat availability is time-sensitive and should not be treated as permanently cached data.
- Add or update automated tests when changing booking, payment, permission, or concurrency behavior.
- Before adding a feature, inspect the existing service layer and API tests rather than duplicating business rules in views or frontend code.

## Current limitations

- Payments are simulated; no real payment provider is connected.
- Refund handling is not automated.
- Some organizer reporting and account-management capabilities are not implemented. See [`frontend/BACKEND_GAPS.md`](frontend/BACKEND_GAPS.md) for integration notes.

## Project ownership and contributions

Add your name, project role, and actual contributions here before publishing this repository. If this codebase originated from another repository or was built by a team, retain the appropriate attribution and distinguish your own work from inherited work.

---

**Local development project.** No live website or cloud API is required to run the application.
