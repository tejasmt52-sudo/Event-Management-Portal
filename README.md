# Event Management Portal

A full-stack web app for running events. Organizers publish events and manage attendees,
attendees browse and register (with automatic waitlisting), and admins manage users and roles.

## Features

- Browse, search and filter upcoming events
- Sign up / log in with JWT authentication and bcrypt-hashed passwords
- One-click registration with capacity limits, automatic waitlist and waitlist promotion on cancellation
- Organizer dashboard: create, cancel and delete events, view attendees, check people in
- Admin panel: platform stats and role management
- REST API with role-based access control, input validation, rate-limited auth routes and security headers
- Zero-build frontend (plain HTML, CSS and JavaScript) served by the same Express server

## Tech stack

Node.js 20+, Express, SQLite (`better-sqlite3`), JSON Web Tokens, vanilla JS frontend.

## Getting started

```bash
npm install
cp .env.example .env        # then set JWT_SECRET
npm run seed                # optional: demo users and events
npm start                   # http://localhost:3000
```

Use `npm run dev` for auto-restart while developing, and `npm test` to run the test suite.

### Demo accounts (created by `npm run seed`)

| Role | Email | Password |
| --- | --- | --- |
| Admin | admin@example.com | admin12345 |
| Organizer | organizer@example.com | organizer12345 |
| Attendee | attendee@example.com | attendee12345 |

These are for local development only. Do not seed demo accounts in production.

### Docker

```bash
export JWT_SECRET=$(openssl rand -hex 32)
docker compose up --build
```

The SQLite database is stored in the `portal-data` volume.

## Project structure

```
src/
  app.js                 Express app factory (middleware + routes)
  server.js              Entry point
  config/                Environment configuration
  db/                    SQLite connection, schema.sql, seed script
  middleware/            JWT auth, role checks, request validation
  routes/                auth, events, registrations, admin
public/                  Frontend (index.html, css/, js/)
tests/                   API tests (node:test)
docs/API.md              Endpoint reference
.github/workflows/       CI
```

## Configuration

| Variable | Default | Description |
| --- | --- | --- |
| `PORT` | `3000` | HTTP port |
| `JWT_SECRET` | dev placeholder | Signing secret. **Required** when `NODE_ENV=production`. |
| `JWT_EXPIRES_IN` | `7d` | Token lifetime |
| `DB_PATH` | `./data/portal.db` | SQLite file location |

## Roles

New sign-ups are always attendees. An admin promotes users to organizer or admin from the Admin page.
To create your first admin, run `npm run seed` or update the `role` column in the database directly.

## API

See [docs/API.md](docs/API.md).

## License

MIT
