# MarketingAutomationEngine

A marketing automation engine. You define automations as `trigger → conditions → actions`. The app takes in behavioural events, such as a contact signing up or placing an order, and matches each one against the active automations. It then runs the automation's steps one at a time on a queue, including steps that wait days before they run.

The project is in early development. The backend and frontend are scaffolded, and the engine itself is being built.

## Repository layout

| Folder | What it is | Docs |
| --- | --- | --- |
| [`backend/`](backend) | Laravel 13 API on PHP 8.4 and PostgreSQL: event ingestion, automations and queue workers | [backend/README.md](backend/README.md) |
| [`frontend/`](frontend) | Angular 22 single-page app for managing contacts and automations | [frontend/README.md](frontend/README.md) |

The two apps are installed and run separately. Each folder's README covers its requirements, setup, configuration and tests.

## Quick start

Run each app in its own terminal.

```bash
# Backend: create the PostgreSQL database first (see backend/README.md)
cd backend
cp .env.example .env   # set DB_PASSWORD
composer setup
composer dev           # http://localhost:8000

# Frontend
cd frontend
npm install
npm start              # http://localhost:4200
```

## License

MIT
