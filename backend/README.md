# MarketingAutomationEngine — Backend

The Laravel 13 API behind MarketingAutomationEngine. It ingests behavioural events, matches them against automations (`trigger → conditions → actions`), and runs each step on a queue.

This file covers working on the backend. The [root README](../README.md) has the product overview, domain model, execution flow and design rationale. The Angular client is in [`../frontend`](../frontend).

## Current status

The backend is a freshly scaffolded Laravel 13 application. What exists today:

- Default migrations only: `users`, `cache`, `jobs`
- `routes/web.php` (welcome page) and `routes/console.php`. There is no `routes/api.php` yet.
- The health check at `GET /up`
- JSON error rendering for any `api/*` request, configured in `bootstrap/app.php`

The rest of the engine described in the root README has not been built yet. That includes event ingestion, automations, runs, Sanctum, Horizon and the `app/Domain` layer.

## Requirements

- PHP 8.4 with the `pdo_pgsql` and `pdo_sqlite` extensions (SQLite is used by the test suite)
- Composer 2
- Node.js 22+ and npm, for Vite and Tailwind, which build the backend's own Blade assets
- PostgreSQL 16

## Setup

**1. Create the database and role.** The database name is mixed case, so quote it. Without quotes, PostgreSQL folds it to lower case and the connection fails.

```sql
CREATE ROLE marketing_app LOGIN PASSWORD 'change-me';
CREATE DATABASE "MarketingAutomationMaster" OWNER marketing_app;
```

**2. Configure the environment.** Copy `.env.example` and set `DB_PASSWORD`:

```bash
cp .env.example .env
```

**3. Install and migrate:**

```bash
composer setup
```

`composer setup` runs `composer install`, `key:generate`, `migrate --force`, `npm install` and `npm run build`. It migrates straight away, so do step 2 first.

## Running locally

```bash
composer dev
```

This starts four processes together:

| Name | Command | Purpose |
| --- | --- | --- |
| `server` | `php artisan serve` | App at <http://localhost:8000> |
| `queue` | `php artisan queue:listen --tries=1 --timeout=0` | Processes queued jobs |
| `logs` | `php artisan pail --timeout=0` | Live log tail |
| `vite` | `npm run dev` | Asset dev server with hot reload |

The frontend runs separately: `cd ../frontend && npm start` serves it at <http://localhost:4200>.

## Configuration

Notable defaults in `.env.example`:

| Setting | Default | Notes |
| --- | --- | --- |
| `DB_CONNECTION` | `pgsql` | Database `MarketingAutomationMaster`, user `marketing_app`, port `5432` |
| `QUEUE_CONNECTION` | `database` | Uses the `jobs` table. Redis and Horizon are planned. |
| `CACHE_STORE`, `SESSION_DRIVER` | `database` | |
| `MAIL_MAILER` | `log` | Mail is written to `storage/logs/laravel.log` instead of being sent |
| `APP_URL` | `http://localhost` | Set it to `http://localhost:8000` when using `php artisan serve` |

## Testing and code style

```bash
composer test                                   # clears the config cache, then runs the full suite
php artisan test --compact                      # full suite
php artisan test --compact --filter=SomeTest    # a single test or class
vendor/bin/pint --dirty                         # format changed PHP files
```

Tests are PHPUnit 12 classes in `tests/Unit` and `tests/Feature`. `phpunit.xml` runs them against in-memory SQLite, with a synchronous queue and in-memory mail, cache and session. Planned features use PostgreSQL-specific storage (JSONB columns, GIN indexes), and tests that cover them will need a PostgreSQL test database.

## AI-assisted development

The backend is set up for [Laravel Boost](https://laravel.com/docs/ai):

- `CLAUDE.md` holds the coding guidelines agents follow in this folder.
- `.mcp.json` registers the Boost MCP server (`php artisan boost:mcp`). It gives agents access to the database schema, read-only queries, logs and version-specific docs.
- `.claude/skills/` holds the `laravel-best-practices` and `deploying-laravel-cloud` skills.
- `laravel/pao` switches PHPUnit to compact JSON output when an agent runs the tests.

`composer update` runs `php artisan boost:update` afterwards, which refreshes the guidelines and skills.

## License

MIT
