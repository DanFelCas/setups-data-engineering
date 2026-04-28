# Apache Superset Production Deployment Guide

This guide walks you through deploying Apache Superset using Docker Compose with PostgreSQL and Redis, following best practices for a production setup.

Two paths are provided:

- **Path A — Official Setup:** uses the Apache Superset repository's built-in `docker-compose.yml` with minimal configuration
- **Path B — Custom Setup:** a more controlled, version-pinned deployment with explicit environment configuration

---

## Path A: Official Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/apache/superset.git
cd superset
```

### Step 2: Edit the `.env` File

The repository includes a `.env` file with defaults. At minimum, update the following values:

```env
SUPERSET_ENV=production
SUPERSET_SECRET_KEY=<generate with: openssl rand -base64 42>
```

### Step 3: Start Superset

```bash
docker compose up
```

The official `docker-compose.yml` handles database migrations, admin user creation, and role setup automatically via `docker-init.sh`. First run takes 5–10 minutes while images are pulled and built.

Once you see `Starting web server on port 8088` in the logs, open `http://localhost:8088`.

> **Default credentials:** `admin` / `admin`. Change these immediately after first login.

---

## Path B: Custom Setup

Use this path for version-pinned, reproducible deployments where you need full control over configuration.

### Step 1: Clone and Pin to a Specific Version

```bash
git clone --depth=1 https://github.com/apache/superset.git
cd superset

export TAG=5.0.0
git fetch --depth=1 origin tag $TAG
git checkout $TAG

# Confirm version
git describe --tags
```

Pinning to a tag ensures every deployment uses the same known-good code, rather than silently picking up a new release on rebuild.

---

### Step 2: Configure Environment Variables

The repository includes `docker/.env` with defaults. Edit it directly, or create a `docker/.env-local` file to override specific values without modifying the tracked file — `docker-compose.yml` loads both, with `.env-local` taking precedence.

Key values to set in `docker/.env` (or `docker/.env-local`):

```env
SUPERSET_ENV=production

# Signs session cookies and encrypts stored credentials.
# Changing this after deployment invalidates all existing sessions.
SECRET_KEY=<generate with: openssl rand -base64 42>

# Database connection — Superset builds the connection URI from these variables
DATABASE_DIALECT=postgresql
DATABASE_HOST=db
DATABASE_PORT=5432
DATABASE_DB=superset
DATABASE_USER=superset
DATABASE_PASSWORD=<your_secure_password>

# Admin user created automatically by docker-init.sh during first startup
ADMIN_USERNAME=admin
ADMIN_FIRST_NAME=Admin
ADMIN_LAST_NAME=User
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=<your_secure_password>

> Prefer `docker/.env-local` for sensitive overrides — it is ignored by Git by default.

---

### Step 3: Build the Images

```bash
docker compose build
```

Builds the Superset image with all Python dependencies and any local customizations applied.

---

### Step 4: Start Services

```bash
docker compose up -d
```

Starts all services (Superset, PostgreSQL, Redis, and Celery workers if configured) in the background.

---

### Step 5: Wait for Containers to Become Healthy

```bash
docker ps
docker compose logs -f superset
```

Wait until you see `Starting web server` in the Superset logs before running initialization. The PostgreSQL container may still be starting up, and running migrations against it too early will fail.

---

### Step 6: Initialization

Initialization runs automatically via the `superset-init` service, which executes `docker-init.sh` on first startup. This applies database migrations, creates the admin user from the env variables set in Step 2, and loads default roles and permissions.

The `superset` and `superset-worker` services are configured with `depends_on: superset-init`, so they will not start until initialization completes successfully.

To monitor progress:

```bash
docker compose logs -f superset-init
```

---

## 5. Services Breakdown

| Service                 | Role                                               | Port | Notes                                           |
|-------------------------|----------------------------------------------------|------|-------------------------------------------------|
| `superset`              | Web server — UI and REST API                       | 8088 | Put behind a reverse proxy (NGINX) with TLS     |
| `db`                    | PostgreSQL — stores dashboards, users, connections | 5432 | Exposed on 5433 to avoid conflicts with local PostgreSQL |
| `redis`                 | Cache and message broker                           | 6379 | Required for async queries, alerts, and reports |
| `superset-init`         | Runs migrations, creates admin user, loads roles   | —    | Runs once on startup; other services wait for it |
| `superset-worker`       | Celery worker — runs background tasks              | —    | Required for async query execution and alerts   |
| `superset-worker-beat`  | Celery beat — schedules recurring tasks            | —    | Required for scheduled reports and alerts       |

---

## 6. Mounted Volumes

| Host Path      | Container Path         | Purpose                                      |
|----------------|------------------------|----------------------------------------------|
| `./docker/`    | `/app/docker/`         | Init scripts, bootstrap scripts, and config  |
| `superset_home`| `/app/superset_home/`  | Persistent Superset home (named volume)      |
| `db_home`      | `/var/lib/postgresql/` | Persistent PostgreSQL data (named volume)    |
| `redis`        | `/data/`               | Persistent Redis data (named volume)         |

---

## 7. Post-Setup Verification

```bash
docker ps                         # confirm all containers are "Up"
docker compose logs -f            # check for errors across all services
```

Open `http://localhost:8088`, log in, and navigate to **Settings → Database Connections → + Database** to add a test connection and confirm Superset can reach your data sources.

- Superset UI: `http://localhost:8088`

---

## 8. Upgrading

```bash
export TAG=5.1.0
git fetch --depth=1 origin tag $TAG
git checkout $TAG

docker compose build
docker compose up -d

# Always run after an upgrade to apply schema changes
docker compose exec superset superset db upgrade
docker compose exec superset superset init
```

Check the [Superset changelog](https://github.com/apache/superset/blob/master/CHANGELOG.md) for breaking changes before upgrading.

---


## 9. Cleanup

```bash
docker compose down -v
```

> **Warning:** `-v` permanently deletes all volumes, including the metadata database. Omit it to stop services while preserving data.

---

## 11. Production Checklist

- [ ] `SUPERSET_SECRET_KEY` is set to a strong, unique value
- [ ] Default `admin`/`admin` credentials have been replaced
- [ ] Metadata database is external PostgreSQL (not SQLite)
- [ ] Redis is configured and `worker` is running
- [ ] Superset is behind a reverse proxy with TLS
- [ ] Version is pinned to a specific `TAG`
- [ ] `.env` is excluded from version control
- [ ] Automated backups are configured for the metadata database

---

## 12. References

- [Apache Superset Documentation](https://superset.apache.org/)
- [Superset GitHub Repository](https://github.com/apache/superset)
- [Superset Changelog](https://github.com/apache/superset/blob/master/CHANGELOG.md)
- [Docker Compose Documentation](https://docs.docker.com/compose/)
