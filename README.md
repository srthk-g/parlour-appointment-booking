# Parlour Appointment Booking System

A Flask and SQLite web application for a beauty parlour, allowing customers to register, browse services and book appointments while administrators manage services and bookings.

## Features
- Customer registration and login
- Beauty service catalogue
- Appointment booking
- Appointment management
- Admin dashboard and service management
- Seeded sample services for local demonstrations

## Technology Stack
- Python and Flask
- SQLite
- HTML, CSS, JavaScript and Jinja templates
- Werkzeug password hashing

## Demo Login

There is **no fixed public demo username/password** in the current version.

- **Customer:** Register through the application's Sign Up page.
- **Administrator:** Create/provision an administrator account using the private environment variables `PARLOUR_ADMIN_EMAIL` and `PARLOUR_ADMIN_PASSWORD`. The password must be at least 12 characters.
- **Historical demo account:** `admin@gmail.com` / `1234` is a retired legacy credential and is explicitly disabled by the current seed logic. Do not try to use or publish it.

Do not place the admin email/password in this README or commit them to Git.

## Run Locally

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python app.py
```

Open `http://127.0.0.1:5000`.

## Environment Variables
- `SECRET_KEY`: Strong Flask secret; required in production.
- `PARLOUR_ADMIN_EMAIL`: Email used to provision the administrator account.
- `PARLOUR_ADMIN_PASSWORD`: Unique administrator password (minimum 12 characters).

## Security Notes
Use fictional customer details for demos. Do not use real customer contact information or deploy with default/weak credentials.
