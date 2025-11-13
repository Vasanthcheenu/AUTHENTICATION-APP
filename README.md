# Basic Django Auth

Short description
A simple full‑stack authentication project: Django REST API with JWT (djangorestframework-simplejwt) and a React frontend for user registration and login.

Tech stack
- Backend: Python, Django 4.2, Django REST Framework, SimpleJWT
- Frontend: React, axios, react-router
- DB: PostgreSQL (production) / SQLite (local fallback)
- Dev: python-dotenv, django-cors-headers

Quick start (Windows)
1. Backend
   .venv\Scripts\activate
   pip install -r requirements.txt
   # set .env for Postgres or use sqlite fallback
   python manage.py migrate
   python manage.py runserver

2. Frontend
   cd Frontend
   npm install
   npm start

Notes
- Move sensitive values (SECRET_KEY, DB credentials) to .env before publishing.
- REST endpoints: `/api/user/register/`, `/api/token/`, `/api/token/refresh/`.

