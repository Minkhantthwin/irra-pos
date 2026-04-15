# Irra POS

Multi-tenant SaaS Point of Sale system built with Laravel, Inertia.js, and React.

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend | Laravel 13, PHP 8.3 |
| Frontend | React 19, Inertia.js v3, TypeScript |
| Styling | Tailwind CSS v4, shadcn/ui |
| Database | PostgreSQL 18 (per-tenant schemas via stancl/tenancy) |
| Cache & Queues | Redis |
| Search | Meilisearch (via Laravel Scout) |
| Object Storage | MinIO (S3-compatible) |
| Analytics DB | TimescaleDB |
| Auth | Laravel Fortify + Sanctum |
| Testing | Pest v4 |
| Code Style | Laravel Pint, ESLint, Prettier |

## Architecture

- **Multi-tenancy** — Single database with separate PostgreSQL schemas per tenant (`stancl/tenancy`)
- **Inertia SPA** — Server-driven React pages, no REST overhead for admin/back-office
- **Wayfinder** — Auto-generated TypeScript route functions from Laravel controllers
- **UUID v7 primary keys** — All entities use UUIDs, monetary columns use `NUMERIC(12,2)`

See [docs/pos-saas-architecture.html](docs/pos-saas-architecture.html) for the full architecture blueprint and ERD diagrams. See [docs/schema.md](docs/schema.md) for the complete database schema reference.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for Laravel Sail)
- [Node.js](https://nodejs.org/) ≥ 20
- [pnpm](https://pnpm.io/) (package manager)
- [Composer](https://getcomposer.org/) (only needed if running without Sail)

## Project Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd irra-pos
```

### 2. Install PHP dependencies

```bash
composer install
```

### 3. Environment configuration

```bash
cp .env.example .env
php artisan key:generate
```

### 4. Start Docker services

The project uses [Laravel Sail](https://laravel.com/docs/sail) to manage Docker containers for PostgreSQL, Redis, MinIO, Meilisearch, and TimescaleDB.

```bash
./vendor/bin/sail up -d
```

### 5. Run database migrations

```bash
./vendor/bin/sail artisan migrate
```

### 6. Install frontend dependencies and build

```bash
pnpm install
pnpm run build
```

### 7. Start the development server

```bash
composer run dev
```

This starts the Laravel server, queue worker, log viewer (Pail), and Vite dev server concurrently.

Alternatively, start services individually:

```bash
./vendor/bin/sail artisan serve     # Laravel app
pnpm run dev                        # Vite + HMR
./vendor/bin/sail artisan queue:listen  # Queue worker
```

## Docker Services

| Service | Port | Description |
|---------|------|-------------|
| Laravel App | `80` | Main application |
| PostgreSQL | `5432` | Primary database |
| Redis | `6379` | Cache, sessions, queues |
| MinIO | `9000` / `8900` | S3-compatible object storage / Console |
| Meilisearch | `7700` | Full-text search engine |
| TimescaleDB | `6543` | Time-series analytics database |
| Vite | `5173` | Frontend dev server (HMR) |

## Common Commands

```bash
# Run tests
./vendor/bin/sail artisan test --compact

# Run a specific test
./vendor/bin/sail artisan test --compact --filter=TestName

# Fix PHP code style
./vendor/bin/pint

# Lint & format frontend
pnpm run lint
pnpm run format

# Check all (lint + format + types + tests)
composer run ci:check

# Generate Wayfinder route functions
./vendor/bin/sail artisan wayfinder:generate

# Build for production
pnpm run build
```

## Project Structure

```
app/
├── Actions/Fortify/       # Auth action classes (create user, update profile, etc.)
├── Http/
│   ├── Controllers/       # Route controllers
│   ├── Middleware/         # HTTP middleware
│   └── Requests/          # Form request validation
├── Models/                # Eloquent models
└── Providers/             # Service providers (App, Fortify)

resources/js/
├── pages/                 # Inertia React page components
├── components/            # Reusable React components
├── layouts/               # Page layout wrappers
├── hooks/                 # Custom React hooks
├── lib/                   # Utility functions
├── types/                 # TypeScript type definitions
└── wayfinder/             # Auto-generated route functions

database/
├── factories/             # Model factories for testing
├── migrations/            # Database migrations
└── seeders/               # Database seeders

tests/
├── Feature/               # Feature/integration tests
└── Unit/                  # Unit tests

docs/
├── pos-saas-architecture.html  # Architecture blueprint & ERD diagrams
└── schema.md                   # Full database schema reference
```
