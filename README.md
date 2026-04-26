# Drupal + Next.js — Study Project

Study project implementing a **decoupled (headless) Drupal** architecture with **Next.js** as the frontend, consuming content through JSON:API.

## Goal

Learn and document the construction of a modern headless stack from scratch, including:

- Pure Docker with custom images (no tools like DDEV or Lando)
- Drupal 10 as a content backend exposing JSON:API
- Next.js 15 (App Router) as the frontend with React Server Components
- Integration, caching, and revalidation between the two systems

## Status

🚧 **In development** — Phase 1 complete: Docker infrastructure ready

## Structure

├── docker/
│   ├── php/
│   │   └── Dockerfile          # Custom PHP-FPM image build instructions
│   └── nginx/
│       └── default.conf        # Nginx server config
├── drupal/                     # Drupal codebase (mounted into containers)
├── nextjs/                     # Next.js codebase (Phase 4+)
├── docker-compose.yml          # Service orchestration
├── .env.example                # Environment variable template
└── .gitignore

## Architecture

┌─────────────────────────────────────────────────────────────┐
│  Docker network (estudos_drupal_nextjs_default)             │
│                                                             │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐               │
│  │  nginx   │───▶│   php    │───▶│ mariadb  │               │
│  │  :80     │    │  :9000   │    │  :3306   │               │
│  └────┬─────┘    └──────────┘    └──────────┘               │
│       │                                                     │
└───────┼─────────────────────────────────────────────────────┘
│
│ host port 8090
▼
Browser

## Requirements

- Docker 20+ and Docker Compose v2+
- Git
- Node.js 20+ (for running Next.js outside containers — Phase 4+)

## Getting started

### 1. Clone the repository

```bash
git clone git@github.com:devcamila/drupal-nextjs-study.git
cd drupal-nextjs-study
```

### 2. Create your local environment file

Copy the template and review the values. The defaults work out of the box for local development:

```bash
cp .env.example .env
```

> ⚠️ Never commit `.env` — it contains credentials and is gitignored.

### 3. Build and start the stack

```bash
docker compose up --build
```

The first run will:

- Build the custom PHP image (~2 minutes — compiles PHP extensions from source)
- Pull `nginx:1.27-alpine` and `mariadb:11.4` from Docker Hub
- Create the Docker network and named volume for the database
- Start all three services in dependency order (mariadb → php → nginx)

Subsequent runs are much faster (cache reused). To run in the background:

```bash
docker compose up -d
```

### 4. Verify the stack is running

In another terminal:

```bash
# All three containers should be Up; mariadb should report (healthy)
docker compose ps

# Nginx should respond with 404 (Drupal not installed yet — expected)
curl -I http://localhost:8090

# PHP-FPM should report its version
docker compose exec php php --version

# PHP should connect to the database successfully
docker compose exec php php -r 'new PDO("mysql:host=mariadb;dbname=drupal", "drupal", "drupal_local_dev"); echo "Connected!\n";'
```

If all four pass, the infrastructure is ready for Drupal installation (Phase 2).

## Useful commands

```bash
# Stop containers (data preserved)
docker compose stop

# Stop and remove containers (data preserved in named volume)
docker compose down

# Stop, remove containers AND wipe database volume (full reset)
docker compose down -v

# Open a shell inside the PHP container (for composer, drush, etc.)
docker compose exec php bash

# Open a MySQL shell as root
docker compose exec mariadb mariadb -uroot -p

# Tail logs from all services
docker compose logs -f

# Tail logs from a single service
docker compose logs -f nginx
```

## Phases

- ✅ **Phase 1** — Docker infrastructure (PHP + Nginx + MariaDB)
- ⏳ **Phase 2** — Drupal 10 installation and content modeling
- ⏳ **Phase 3** — JSON:API exposure and CORS configuration
- ⏳ **Phase 4** — Next.js 15 setup and Drupal client
- ⏳ **Phase 5** — Listing, detail pages, taxonomy filters
- ⏳ **Phase 6** — ISR, on-demand revalidation, deployment