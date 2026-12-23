# Frontend

React 19 + TypeScript + Vite + Tailwind CSS frontend for the locally running Django event ticketing API.

## Run locally

Start the backend first from the repository root (see the root README), then run:

```bash
cp .env.example .env
npm ci
npm run dev
```

Open `http://localhost:5173`.

The default API URL is `/api`; the Vite development server proxies it to `http://localhost:8000`. You can change `VITE_API_BASE_URL` in `frontend/.env` if your local backend uses a different address. These values are public and included in the browser bundle, so never put credentials or secrets in a `VITE_*` variable.

## Features

- Event listing and event detail with a seat map.
- Attendee registration, sign-in, bookings, hold countdown, and eligible cancellation.
- Organizer event creation/editing and bulk seat creation.
- English and Arabic translations with RTL layout.
- Simulated payment experience only.

## Quality checks

```bash
npm run lint
npm run typecheck
npm run test
npm run build
```

## Authentication and payments

The access token is held in memory and the refresh token is stored in `sessionStorage`. This is not an XSS-proof authentication design; review the backend/frontend integration notes before using the application beyond local development.

Payments are simulated. A `202` response means that a payment request was accepted for processing, not that the booking is confirmed. Never use real card details.

## Integration notes

See [`BACKEND_GAPS.md`](BACKEND_GAPS.md) for current API limitations and frontend behavior affected by them.

## Event images

Demo event cover images are stored in `public/images/events/` and matched to event titles in `src/features/events/photos.ts`. Events without a matching image use the fallback artwork.
