# Kconvertor-server

Backend server of Korean Convertor project

Using [ExchangeRateAPI](https://www.exchangerate-api.com/)

## Run Locally

### 1. Go to the project directory

```bash
  cd app
```

### 2. Install dependencies

This project uses [uv](https://docs.astral.sh/uv/) to manage Python and dependencies.

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh  # install uv if needed
uv sync
```

Add a dependency with `uv add <package>` (or `uv add --dev <package>` for dev tools).
`requirements.txt` is generated from `uv.lock` by a pre-commit hook: do not edit it by hand.

### Git hooks (pre-commit)

```bash
uv run pre-commit install
```

On each commit, the hooks reformat the code with black, keep `uv.lock` and `requirements.txt` in sync,
and check that the commit message follows [Conventional Commits](https://www.conventionalcommits.org/) via commitizen
(e.g. `feat: add login route`). Use `uv run cz commit` for a guided commit message.

### 3. Configure environment variables

Create a `.env` file at the root of the project with the following variables:

```
FLASK_APP=app.py
FLASK_RUN_HOST=0.0.0.0
FLASK_RUN_PORT=5000
DATABASE_URL=postgresql://user:password@host/dbname
EXCHANGE_RATE_API_KEY=your_api_key
GOOGLE_CLIENT_ID=your_oauth_client_id.apps.googleusercontent.com
```

Replace the placeholder values with your actual configuration.

### 4. Setup the database

Start Postgres (only the `db` service from `docker-compose.yml`), then create the tables from the existing migrations:

```bash
docker compose up -d db       # Postgres on localhost:5432
uv run alembic upgrade head   # creates or updates the tables
```

When Flask runs on your machine, the database host is `localhost`: set `DB_HOST=localhost` in `.env`.
Inside Docker Compose it is the service name, `db`.

Alembic is already set up. Do not run `alembic init` or create an "initial migration": see [Database Migrations with Alembic](#database-migrations-with-alembic).

### 5. Start the server

```bash
  uv run flask run
```

## Run with Docker

To run the application using Docker, follow these steps:

### 1. Build and run the Docker container

At the root of the project (where the `Dockerfile` is located), run the following command to build and start the Docker container:

```bash
docker build -t kconvertor-server .
docker run -p 5000:5000 kconvertor-server
```

### 2. Access the application

Once the Docker container is running, access the application by visiting `http://localhost:5000` in your browser.

## Run with Docker Compose

If you want to use `docker-compose` to manage your application and any dependencies (e.g., a PostgreSQL database), follow these steps:

### 1. Create the services using Docker Compose

Make sure you're in the root directory where the `docker-compose.yml` file is located, then run:

```bash
docker-compose up
```

This will start both the Flask application and the PostgreSQL database container.

### 2. Access the application

Once the services are running, access the application by visiting `http://localhost:5000` in your browser.

### 3. Stop the services

To stop the services, run:

```bash
docker-compose down
```

## Database Migrations with Alembic

This project uses Alembic for database migrations. The schema is versioned in `migrations/versions/`.

### Configuration

- `alembic.ini` is committed and holds no secrets: do not edit it to add a database URL.
- The database URL comes from `DATABASE_URL`. `migrations/env.py` loads the `.env` at the root of the project when you run `alembic` from your machine.
- In Docker, `entrypoint.sh` runs `alembic upgrade head` each time the app container starts.

### Changing the schema

```bash
# 1. Bring your local database up to date
uv run alembic upgrade head

# 2. Edit a model in app/models/, then generate a revision
uv run alembic revision --autogenerate -m "add google_id to users"   # or: ./scripts/migrate.sh "add google_id to users"

# 3. Review the generated file in migrations/versions/, then apply it and test
uv run alembic upgrade head

# 4. Check that the downgrade works
uv run alembic downgrade -1 && uv run alembic upgrade head
```

Autogenerate can miss or get wrong:

- renames: it sees a drop plus an add, so the data is lost;
- server defaults;
- data migrations;
- `NOT NULL` columns on tables that already have rows: add a `server_default`.

Commit the model change and the revision file in the same PR.
Back up the database before deploying a migration that drops or alters columns.

### Existing database that was never stamped

If the app container stops with "tables exist but the database is not stamped by Alembic", mark the database as already at the baseline. Run this once:

```bash
docker compose run --rm --entrypoint alembic app stamp 0001_baseline
```

See `docs/RUNBOOK.md`, "Database migrations", for the full procedure (backup and drift check).

## Environment Variables

- **`FLASK_APP`**: The main application file (e.g., `app.py`).
- **`FLASK_RUN_HOST`**: Set to `0.0.0.0` to allow external access.
- **`FLASK_RUN_PORT`**: Port for the application to run on, default is `5000`.
- **`DB_HOST`**: Host for the database.
- **`DB_PORT`**: Port for the database.
- **`DB_USER`**: User for the database.
- **`DB_PASSWORD`**: Password for the database.
- **`DB_NAME`**: Name of the database.
- **`DATABASE_URL`**: PostgreSQL connection string (e.g., `postgresql://user:password@host/dbname`).
- **`EXCHANGE_RATE_API_KEY`**: Your API key for the Exchange Rate API.
- **`GOOGLE_MAPS_API_KEY`**: Your API key for the Google Maps API.
- **`SPACE_ACCESS_KEY`**: Your API key for the Digital Ocean Spaces.
- **`SPACE_SECRET_KEY`**: Your API key for the Digital Ocean Spaces.
- **`SPACE_REGION`**: The region of the Digital Ocean Spaces.
- **`SPACE_NAME`**: The name of the Digital Ocean Spaces.
- **`DISCORD_WEBHOOK_URL`**: The link of your Webhook on Discord (optional)
- **`CLIENT_URL`**: The link of your frontend
