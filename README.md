# Django Project

This is a Django web application with built-in user authentication.

## Features

- User registration and login system
- Django's built-in authentication middleware
- Protected home page (requires login)
- Clean, responsive UI with custom CSS
- Session management
- CSRF protection

## Project Structure

```
loan-payments-sample-app/
├── myproject/           # Main project settings
│   ├── settings.py     # Django settings with auth middleware
│   ├── urls.py         # Main URL configuration
│   └── wsgi.py         # WSGI application
├── accounts/            # User authentication app
│   ├── views.py        # Login, logout, register views
│   └── urls.py         # Auth URL patterns
├── templates/           # HTML templates
│   ├── base.html       # Base template
│   └── accounts/       # Auth-related templates
│       ├── home.html
│       ├── login.html
│       └── register.html
├── static/              # Static files (CSS, JS, images)
│   └── css/
│       └── style.css
├── manage.py           # Django management script
└── db.sqlite3          # SQLite database
```

## Setup Instructions

The project is already set up with a virtual environment and all dependencies installed.

### Create a Superuser (Admin)

The application will be available at: `http://127.0.0.1:8000/`

## Available URLs

- `/` - Home page (requires login)
- `/login/` - User login
- `/register/` - User registration
- `/logout/` - User logout
- `/admin/` - Django admin interface

## Authentication Middleware

The project includes Django's built-in authentication middleware:

- `django.contrib.auth.middleware.AuthenticationMiddleware` - Associates users with requests
- `django.contrib.sessions.middleware.SessionMiddleware` - Manages sessions
- `django.middleware.csrf.CsrfViewMiddleware` - CSRF protection
- `django.contrib.messages.middleware.MessageMiddleware` - Flash messages

## Default Settings

- **Database**: SQLite3 (db.sqlite3)
- **Debug**: True (for development)
- **Login URL**: `/login/`
- **Login Redirect**: `/` (home page)
- **Logout Redirect**: `/login/`

## Security Note

⚠️ The `SECRET_KEY` in settings.py should be changed before deploying to production. Also set `DEBUG = False` in production.

## Next Steps

1. Create a superuser to access the admin panel
2. Run the development server
3. Visit `http://127.0.0.1:8000/register/` to create a user account
4. Log in and explore the application

Enjoy your Django application!
