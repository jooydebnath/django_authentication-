# Django Authentication Demo

A Django authentication demo — project `auth` with a `userapp` app and shared templates for login/registration flows.

## Tech

Python · Django (via Pipenv) · SQLite · HTML templates + static files

## Run locally

```bash
pipenv install
pipenv shell

python manage.py migrate
python manage.py runserver      # http://127.0.0.1:8000/
```

Optional: `python manage.py createsuperuser` for `/admin/`, and `python manage.py collectstatic` before deploying static files.

## Project structure

```
auth/        Project settings and root URLs
userapp/     User app (account pages/flows)
templates/   Shared templates
static/      Static assets
db.sqlite3   Local SQLite database
manage.py    Django CLI entrypoint
```

## License

Personal project — all rights reserved.
