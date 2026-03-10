# Event Management API

> A RESTful backend API for managing events, user enrollment, and authentication — built with Django REST Framework, Dockerized with PostgreSQL, and shipped with GitHub Actions CI for automated testing and linting.

[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python)](https://python.org)
[![Django](https://img.shields.io/badge/Django_REST_Framework-3.x-092E20?style=flat-square&logo=django)](https://django-rest-framework.org)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-336791?style=flat-square&logo=postgresql)](https://postgresql.org)
[![Docker](https://img.shields.io/badge/Docker-containerized-2496ED?style=flat-square&logo=docker)](https://docker.com)

---

## What It Does

A production-structured Django REST Framework API with full user authentication, event management, and enrollment workflows. Built with a Dockerized PostgreSQL database, custom user model, and GitHub Actions CI pipeline for automated testing and linting on every push.

### Endpoints

| Module | Functionality |
|---|---|
| **User API** | Registration, login, token authentication, custom user model |
| **Event API** | Create, list, and manage events — organized event listing feature |
| **Enrollment API** | Enroll users into events, manage enrollment records |
| **Core** | Shared models, migrations, management commands |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Django REST Framework (Python) |
| Database | PostgreSQL (via Docker service) |
| Containerization | Docker + Docker Compose (Python Alpine image) |
| CI/CD | GitHub Actions — automated test + lint on every push |
| Auth | Token authentication (DRF built-in) |
| Code Quality | Flake8 linting |

---

## Project Structure

```
Event-Management-API/
├── app/
│   ├── app/              # Django project config (settings, urls, wsgi, asgi)
│   ├── core/             # Shared models, migrations, management commands
│   │   └── tests/        # Unit tests
│   ├── enrollment/       # Enrollment API
│   ├── event/            # Event API
│   └── user/             # User API + token auth
├── .flake8               # Linting config
├── db.sqlite3            # Dev database
└── manage.py
```

---

## Key Implementation Details

- **Custom user model** — extended Django's AbstractUser for flexible auth
- **Token authentication** — endpoint returns auth token on login; used to secure all protected routes
- **Docker Compose setup** — `app` service waits for `db` service to be ready via custom `wait_for_db` management command before running migrations
- **PostgreSQL via Docker** — psycopg2 installed via Alpine dependencies in Dockerfile; db environment variables configured in Compose
- **GitHub Actions CI** — runs flake8 linting and full test suite on every push; `wait_for_db` integrated into workflow run process

---

## Getting Started

```bash
git clone https://github.com/AbhayParasharhere/Event-Management-API.git
cd Event-Management-API

# Run with Docker (recommended)
docker-compose up --build

# The app service waits for PostgreSQL to be ready, then migrates and starts
# API available at http://localhost:8000
```

**Without Docker:**
```bash
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver
```

---

## Purpose

Built to learn production backend patterns — specifically Docker + PostgreSQL setup, DRF token auth, custom user models, and CI/CD with GitHub Actions. This project directly preceded my co-op at Input Logic Canada, where I built a Django REST Framework API solo under a real client deadline (90% satisfaction rating, 20% reduction in setup time).

---

## Related Projects

- **[Training Portal — Punjab Insurance](https://github.com/AbhayParasharhere/Training_Portal_PI)** — Next.js + Django REST Framework, JWT auth, AWS EC2 backend
- **[PowerCompass Pro](https://github.com/AbhayParasharhere/powercompass-case-study)** — full-stack SaaS CRM (Next.js + Supabase), sole developer, 95% satisfaction
- **[DjangoStudyBuddy](https://github.com/AbhayParasharhere/DjangoStudyBuddy)** — Django full-stack app, ORM, auth, template engine
