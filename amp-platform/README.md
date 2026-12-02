# AMP Creator Platform

Simple web app for creators to log in and claim clips.

## Setup

```bash
cd amp-platform
pip install -r requirements.txt
python app.py
```

Default admin login:
- Email: `admin@amp.tn`
- Password: `changeme123`

**Change the admin password and SECRET_KEY before deploying.**

## Hosting

Works on Render, Railway, Fly.io, or any VPS with Python.

For production:
1. Set a real `SECRET_KEY`
2. Use a proper database (Postgres) instead of SQLite if you expect concurrent use
3. Put uploads on persistent storage (S3 or a volume)
4. Run with gunicorn: `gunicorn app:app`
