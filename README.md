# Portfolio site for a composer (Wagtail CMS)

A Django + Wagtail website built for Mary Gatchell, a composer, to show her
biography, projects (with PDF scores) and upcoming shows. Content is edited
in the Wagtail admin; shows are an orderable list on the home page (name,
date and time, venue and map link, description, poster, ticket link).

`TODO(you):` say how this came about (class project, paid work, a
professor's request), what you built versus what came from the Wagtail
starter template. (`ALLOWED_HOSTS` in production lists marygatchell.com.)

## Stack

- Django 5.1, Wagtail 6.3, PostgreSQL in production (SQLite locally)
- Gunicorn in a `python:3.12-slim` Docker image
- Sentry for error reports, tracing 5% of requests
- Per-site page cache in production: rendered pages are kept for 600 s in a
  file-based cache (`.cache/`) to cut time-to-first-byte (added May 2026)

## Repository layout (needs cleaning up)

The repo currently holds **three overlapping copies** of the project:

| Folder | State |
|---|---|
| `marygatchell/` | the copy edited in 2026; secrets read from environment variables |
| repo root (`settings/`, `home/`, `templates/`, `static/`…) | an older copy, partly kept in step (PDFs and templates were updated in both) |
| `marygatchell/Project/` | a third partial copy (settings, static, templates) |

It also tracks files the `.gitignore` now excludes: `db.sqlite3`,
`__pycache__/` files, `.cache/`, `media/` and `.DS_Store`.

`TODO(you):` which copy is the one you deploy?

## Run it locally

From the folder you deploy (assumed `marygatchell/` below):

```bash
cd marygatchell
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cp ../.env.example .env        # then fill in the values
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver     # admin at http://localhost:8000/admin
```

`TODO(you):` check these steps; the settings module and `.env` loading may
differ from what is written here.

`TODO(you):` if you used AI coding assistants on this (for example for the
May 2026 changes), add the line "Built with help from AI coding assistants."
