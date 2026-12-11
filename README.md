# CMSC 426 Assignment 3 — VCU Course Override Portal

## Features
- Student registration, login, and logout
- Password hashing and role-based admin authorization
- Course override form with server-side validation
- Student dashboard and admin request management
- Flash messages and confirmation page
- Custom 404 and 500 pages
- Jinja2 base template and Bootstrap 5 styling
- SQLite database with Flask-Migrate migrations
- Optional email notifications
- Pytest tests

## Setup (Windows / VS Code)

1. Open this folder in VS Code.
2. Create and activate a virtual environment:

   ```powershell
   python -m venv venv
   .\venv\Scripts\activate
   ```

3. Install packages:

   ```powershell
   pip install -r requirements.txt
   ```

4. Copy `.env.example` to `.env`. Change `SECRET_KEY` to a long random value.
   Email fields may stay blank; email sending is optional until configured.

5. Initialize the database migration repository (first time only):

   ```powershell
   $env:FLASK_APP = "run.py"
   flask db init
   flask db migrate -m "Initial database"
   flask db upgrade
   ```

6. Start the website:

   ```powershell
   python run.py
   ```

7. Open http://127.0.0.1:5000

## Create an administrator

With the virtual environment active and `FLASK_APP` set:

```powershell
flask create-admin
```

Enter an email, name, and password of at least 12 characters. Do not register an admin through the public student registration form.

## Run tests

```powershell
pytest
```

## Email configuration

For Gmail, use a Google App Password (not your normal Google password) in `MAIL_PASSWORD`.
Set `MAIL_USERNAME` and `MAIL_DEFAULT_SENDER` to the sending account. If email is not configured, requests still save and the app logs that the email was skipped.

## Notes

- This is a coursework demonstration, not an official VCU system.
- The app uses Bootstrap 5 from a CDN, so an internet connection is needed for Bootstrap styling.
- Do not commit `.env`, passwords, or email credentials.
- Use Flask-Migrate for schema changes; do not use `db.create_all()` in the normal app startup.
