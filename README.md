# FileNest

A Django web application for file sharing and user management.

## Features

- User authentication (login, register, logout)
- User profiles with profile pictures
- File upload and management
- Search users and posts
- Share files with other users

## Tech Stack

- Python 3.13
- Django 6.0
- SQLite3
- Bootstrap 4

## Setup

```bash
# Install dependencies
pip install Django django-crispy-forms crispy-bootstrap4 Pillow

# Run migrations
python django_web_app/manage.py migrate

# Create superuser
python django_web_app/manage.py createsuperuser

# Run server
python django_web_app/manage.py runserver
```

## Access

- **App:** http://127.0.0.1:8000/
- **Admin:** http://127.0.0.1:8000/admin/
