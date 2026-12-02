# Tracker

A lightweight issue tracker built with Django. Teams organise work into **projects**, track **issues** through a simple status workflow, and discuss them in **comments**. The app provides a server-rendered web UI, a staff admin, a REST API with OpenAPI docs, and background jobs for notifications.

---

## Table of contents

- [Features](#features)
- [Tech stack](#tech-stack)
- [Requirements](#requirements)
- [Quick start](#quick-start)
- [Configuration](#configuration)
- [Common commands](#common-commands)
- [Project structure](#project-structure)
- [REST API](#rest-api)
- [Background jobs](#background-jobs)
- [Testing](#testing)
- [Deployment](#deployment)
- [Contributing](#contributing)
- [License](#license)

---

## Features

- **Projects, issues and comments** with an `Open → In progress → Done` workflow and assignees
- **Access control:** users only see projects they are members of
- **Web UI:** issue list with filtering and pagination, issue detail, create and edit forms
- **Django admin** for staff, with search, filters and inline comments
- **REST API** (Django REST Framework) with filtering, pagination and a Swagger UI
- **Background notifications** through Celery, sent only after the database transaction commits
- **Test suite** with pytest, factories and query-count checks against N+1 regressions

## Tech stack

| Layer          | Technology                                   |
| -------------- | -------------------------------------------- |
| Language       | Python 3.13                                  |
| Framework      | Django 6.1                                   |
| API            | Django REST Framework, django-filter, drf-spectacular |
| Database       | SQLite (local default), PostgreSQL (production) |
| Background jobs| Celery with Redis                            |
| Static files   | WhiteNoise                                   |
| App server     | Gunicorn                                     |
| Tooling        | uv, pytest, pytest-django, factory-boy       |

## Requirements

- Python 3.13
- [uv](https://docs.astral.sh/uv/) (recommended) or `pip` + `venv`
- Optional: PostgreSQL 15+ and Redis 7+

Docker is **not** required for local development.

## Quick start

### 1. Clone and install

```bash
git clone <repository-url> tracker
cd tracker
uv sync
```

<details>
<summary>Without uv</summary>

**Windows (cmd):**

```bat
python -m venv .venv
.venv\Scripts\activate
pip install -e .
```

**macOS / Linux:**

```bash
python -m venv .venv
source .venv/bin/activate
pip install -e .
```

When not using uv, drop the `uv run` prefix from the commands below.
</details>

### 2. Configure the environment

Copy the example file and adjust the values:

```bash
cp .env.example .env        # Windows: copy .env.example .env
```

### 3. Set up the database

```bash
uv run python manage.py migrate
uv run python manage.py createsuperuser
```

### 4. Run the server

```bash
uv run python manage.py runserver
```

| URL                                   | What                |
| ------------------------------------- | ------------------- |
| http://127.0.0.1:8000/issues/         | Web UI              |
| http://127.0.0.1:8000/admin/          | Admin               |
| http://127.0.0.1:8000/api/issues/     | REST API            |
| http://127.0.0.1:8000/api/docs/       | Swagger UI          |

## Configuration

All settings are read from environment variables (or a local `.env` file).

| Variable               | Required | Default                    | Description                                   |
| ---------------------- | -------- | -------------------------- | --------------------------------------------- |
| `SECRET_KEY`           | Yes      | none                       | Django secret key. Keep it out of version control. |
| `DEBUG`                | No       | `False`                    | Enables debug mode. Never `True` in production. |
| `ALLOWED_HOSTS`        | Prod     | empty                      | Comma-separated host names.                   |
| `CSRF_TRUSTED_ORIGINS` | Prod     | empty                      | Comma-separated origins, e.g. `https://tracker.example.com`. |
| `DATABASE_URL`         | No       | `sqlite:///db.sqlite3`     | e.g. `postgres://user:pass@localhost:5432/tracker` |
| `REDIS_URL`            | No       | `redis://localhost:6379/0` | Celery broker.                                |

Example `.env` for local development:

```dotenv
SECRET_KEY=change-me
DEBUG=True
ALLOWED_HOSTS=127.0.0.1,localhost
```

To work without Redis locally, set `CELERY_TASK_ALWAYS_EAGER = True` in your local settings. Tasks then run immediately inside the request.

## Common commands

| Task                              | Command                                                  |
| --------------------------------- | -------------------------------------------------------- |
| Run the dev server                | `uv run python manage.py runserver`                      |
| Create migrations                 | `uv run python manage.py makemigrations`                 |
| Apply migrations                  | `uv run python manage.py migrate`                        |
| Check for missing migrations      | `uv run python manage.py makemigrations --check --dry-run` |
| Open a Django shell               | `uv run python manage.py shell`                          |
| Run tests                         | `uv run pytest`                                          |
| Production checks                 | `uv run python manage.py check --deploy`                 |
| Start a Celery worker             | `uv run celery -A config worker -l info`                 |
| Start the Celery scheduler        | `uv run celery -A config beat -l info`                   |

## Project structure

```text
tracker/
├── config/                 # Project settings, root URLs, WSGI/ASGI, Celery app
│   ├── settings.py
│   ├── urls.py
│   ├── celery.py
│   ├── asgi.py
│   └── wsgi.py
├── issues/                 # Issues app
│   ├── models.py           # Project, Issue, Comment
│   ├── admin.py
│   ├── forms.py
│   ├── views.py            # Web UI views
│   ├── urls.py
│   ├── serializers.py      # REST API serializers
│   ├── api.py              # REST API viewsets
│   ├── tasks.py            # Celery tasks
│   ├── templates/issues/
│   ├── migrations/
│   └── tests/
├── templates/              # Shared templates (base layout, auth pages)
├── manage.py
├── pyproject.toml
├── .env.example
└── README.md
```

## REST API

The API lives under `/api/` and requires authentication. Results are paginated (50 per page).

| Method      | Endpoint              | Description                         |
| ----------- | --------------------- | ----------------------------------- |
| `GET`       | `/api/issues/`        | List issues (filters: `status`, `project`) |
| `POST`      | `/api/issues/`        | Create an issue                     |
| `GET`       | `/api/issues/{id}/`   | Retrieve an issue                   |
| `PUT/PATCH` | `/api/issues/{id}/`   | Update an issue                     |
| `DELETE`    | `/api/issues/{id}/`   | Delete an issue                     |

Example:

```bash
curl -u alice:password "http://127.0.0.1:8000/api/issues/?status=open"
```

The full schema is available at `/api/schema/`, with interactive docs at `/api/docs/`.

## Background jobs

Notifications (such as alerting an assignee) run in Celery so requests stay fast. Tasks are:

- **enqueued after commit** (`transaction.on_commit`), so a worker never reads uncommitted data
- **passed IDs, not objects**, so they always load fresh data
- **idempotent and retried** with exponential backoff on transient errors

## Testing

```bash
uv run pytest
```

- Tests use `pytest-django` and `factory-boy`. Each test runs in a transaction that is rolled back afterwards.
- Key views have query-count assertions (`django_assert_num_queries`) to catch N+1 regressions.
- CI should also run `makemigrations --check --dry-run` to fail builds with uncommitted model changes.

## Deployment

Recommended production setup:

- **App:** Gunicorn behind a reverse proxy or load balancer that terminates TLS
- **Database:** PostgreSQL, with `CONN_MAX_AGE` and `CONN_HEALTH_CHECKS` enabled
- **Workers:** Celery worker and beat processes with Redis
- **Static files:** `collectstatic` at build time, served by WhiteNoise or a CDN

Release checklist:

- [ ] `python manage.py check --deploy` passes
- [ ] `DEBUG=False`, a real `SECRET_KEY` from a secrets manager, and `ALLOWED_HOSTS` set
- [ ] Migrations run as a separate release step, before the new code takes traffic
- [ ] Migrations are backwards-compatible with the currently running release
- [ ] Error tracking configured and logs written to stdout

## Contributing

1. Create a branch from `main`: `git checkout -b feature/short-description`
2. Make your changes, with tests.
3. Run `uv run pytest` and `uv run python manage.py makemigrations --check --dry-run`.
4. Open a pull request with a short description of the change and how it was tested.

## License

This project is licensed under the MIT License. See [LICENSE](LICENSE) for details.
