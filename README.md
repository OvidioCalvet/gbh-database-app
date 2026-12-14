<div align="center">
    <br>
    <header>
        <h3>
            <b>gbh.app</b>
        </h3>
    </header>
    <br>
    <br>
</div>

# Gainesville Business History

The application is split into three Docker Compose services:

- **frontend** — React/Vite build served by Nginx; Nginx forwards `/api` requests to FastAPI.
- **backend** — FastAPI, `asyncpg`, cookie-based researcher sessions, and versioned SQL migrations.
- **db** — PostgreSQL with a persistent Compose volume and a separate, least-privilege API role.

## Local Compose setup

```bash
cp .env.example .env
# Keep the example database password local; use new secrets for any shared deployment.
docker compose -f compose.yaml -f compose.dev.yaml up --build -d
```

Open <http://localhost:8080>. The development-only researcher login is:

- Username: `admin`
- Password: `password`

These credentials are enabled only by `compose.dev.yaml`; do not use that override in production. The production Compose configuration does not create a default account.

### Load sample data

For a ready-to-try dataset instead of the full research CSV:

```bash
./scripts/seed-sample-data.sh
```

The script copies `.env.example` to `.env` when needed, builds and starts the development stack, and imports 32 sample records from `backend/sample-data/businesses.sample.csv`. The sample covers every broad industry, the newspaper list, ownership types and demographics, open and closed businesses, and a mix of complete and sparse records. The import replaces the local `businesses` table, so reserve it for a disposable local database.

## Researcher accounts

Create an account from the backend container; the command prompts for the password and stores an Argon2id hash:

```bash
docker compose -f compose.yaml -f compose.dev.yaml exec backend \
  python -m app.cli create-user researcher-name
```

Add `--admin` only when the account needs administrator privileges. To reset a password:

```bash
docker compose -f compose.yaml -f compose.dev.yaml exec backend \
  python -m app.cli set-password researcher-name
```

## Import users from the old Dash app

The importer reads the legacy SQLite file read-only, preserves usernames, admin flags, and password hashes, and never prints credentials. Legacy Werkzeug PBKDF2 hashes are upgraded to Argon2id after a successful login.

```bash
docker compose -f compose.yaml -f compose.dev.yaml run --rm \
  -v "/path/to/GBHDashApp/users.db:/run/legacy-users.db:ro" \
  backend python -m app.cli import-legacy-users /run/legacy-users.db
```

The dev `admin` account is reserved for the `admin` / `password` test login; an imported legacy `admin` account is linked to that local account, while other legacy accounts retain their existing hashes. In production, run the base Compose file without `compose.dev.yaml`; the importer then brings across all accounts. Reset any known default legacy password before public deployment:

```bash
docker compose -f compose.yaml run --rm backend \
  python -m app.cli set-password admin
```

For a fresh production database without migrated accounts, create the first admin through the same CLI; it prompts for a new password and does not use the development default:

```bash
docker compose -f compose.yaml run --rm backend \
  python -m app.cli create-user admin --admin
```

## Import business records

The importer replaces the `businesses` table from the CSV export. It cleans each value to match the column type: years become integers, coordinates become numbers, flags become booleans, invalid placeholders become `NULL`, and exact duplicate rows are removed. The original CSV is never modified.

```bash
docker compose -f compose.yaml -f compose.dev.yaml run --rm \
  -v "$PWD/Data_Cleaning_New - Data1.csv:/run/businesses.csv:ro" \
  backend python -m app.cli import-businesses /run/businesses.csv
```

Re-running the command replaces the table rather than appending duplicates. The public database page reads from `GET /api/v1/businesses` and shows 25 records per page. The repository includes `backend/sample-data/businesses.sample.csv`, a 32-row example that can be imported with the same command (or via `./scripts/seed-sample-data.sh`).

## Add, update, and delete records

Sign in at `/login`, then open `/data-entry`. Any active researcher account can:

- **Add Record** — create one new business record. Business name, broad industry, specific industry, source year, source ID, newspaper, in-city-directories, and Google modern business are required; blank optional fields are stored as unknown.
- **Find & Update** — search by business name, owner, address, or industry, select one record, and save changes to that record only.
- **Delete a record** — while editing a selected record, choose **Delete record** and confirm. Deletion is permanent and limited to one record at a time.

These workflows call authenticated FastAPI endpoints that also validate the request origin. Each change records the researcher username in `createdBy` / `updatedBy`. Saving and deleting both check the record's `version`: if another researcher changed the same record after you opened it, the request is rejected with `409 Conflict` instead of overwriting or deleting their work, and the form offers to reload the latest record. This is deliberately not a bulk-import workflow; use `import-businesses` to replace the dataset.

## Production deployment notes

Copy `.env.example` to `.env`, set unique PostgreSQL admin and app passwords and the real HTTPS frontend origin in `ALLOWED_ORIGINS`, and use `APP_ENV=production` with `SESSION_COOKIE_SECURE=true`. Deploy with:

```bash
docker compose -f compose.yaml up --build -d
```

The frontend container serves HTTP internally; terminate HTTPS at the existing AWS reverse proxy or load balancer and forward to the configured `APP_PORT`. Do not expose PostgreSQL publicly. The named `postgres_data` volume persists database files, but production backups must be stored separately from the EC2 instance and periodically restore-tested.

## Checks

```bash
docker compose -f compose.yaml -f compose.dev.yaml exec backend pytest -q
```

For frontend-only checks, run `npm run lint` and `npm run build` from `frontend/`.
