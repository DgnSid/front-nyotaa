# NYOTA — Candidate API

Flask REST API behind **NYOTA**, a recruitment and employment platform for Africa. It manages candidate accounts and profiles, their documents, and an online personality test with automatic scoring.

## Stack

- **Flask 3**, Flask-SQLAlchemy + Flask-Migrate (Alembic), PostgreSQL / MySQL
- **Flask-JWT-Extended** for authentication, **Flask-Bcrypt** for password hashing
- **Cloudinary** for document storage, **Resend** / Flask-Mail for emails
- Gunicorn for production (`wsgi.py`)

## Structure

```
app/
  routes/     auth, candidate, profile, documents, personality test
  services/   business logic (auth, profile, documents, scoring, email, Cloudinary)
  models/     candidate account, profile, education, experience, skills,
              documents, personality test, questions, answers, sessions
migrations/   database migrations (Alembic)
config.py     configuration read from environment variables
wsgi.py       entry point
```

## Features

- Sign-up, login and JWT-protected routes (tokens valid for 2 hours)
- Candidate profile: education, experience, skills
- Document upload (CV, certificates) to Cloudinary
- Personality test: question sessions, answers and automatic scoring into a personality profile

## Run locally

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
# create a .env file with the database URL, JWT secret, Cloudinary and mail settings
flask db upgrade
flask --app wsgi run
```

## Author

**Sid DEGUENON**, full stack developer — [GitHub](https://github.com/DgnSid) · [LinkedIn](https://linkedin.com/in/sid-deguenon368561313)
