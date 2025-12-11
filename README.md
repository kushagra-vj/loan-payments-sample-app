# Loan Payments Sample App

A Django-based loan servicing application that manages loans, payment requests, and payment history with built-in user authentication.

## Features

### Core Servicing Models

#### 1. **Related Party Management**
- Manage contact information for parties associated with loans
- Track first name, last name, email, and phone
- Link multiple related parties to user accounts
- UUID-based identification for security

#### 2. **Loan Management**
- Create and track loans with unique loan numbers
- Monitor loan financial details:
  - Approved amount
  - Disbursed amount
  - Outstanding amount
  - Loan payment amount
- Track payment due dates
- Associate loans with related parties (contacts)

#### 3. **Payment Request System**
- Initiate payment requests for loans
- Multiple payment implementations:
  - Stripe integration
- Payment modes:
  - ACH (Automated Clearing House)
- Payment frequency options:
  - One-time payments
  - Monthly
  - Weekly
  - Bi-weekly
- Track payment status:
  - Initiated
  - Processing
  - Completed
  - Cancelled
- Schedule payments with due dates and next payment dates

#### 4. **Payment History Tracking**
- Complete audit trail of all processed payments
- Track payment amounts and processing timestamps
- Link payments to their originating payment requests and loans
- Chronological ordering of payment records

### Additional Features
- User registration and login system
- Django's built-in authentication middleware
- Protected views (requires login)
- Clean, responsive UI with custom CSS
- Session management
- CSRF protection
- RESTful API endpoints for loan servicing operations

## Project Structure

```
loan-payments-sample-app/
├── myproject/           # Main project settings
│   ├── settings.py     # Django settings with auth middleware
│   ├── urls.py         # Main URL configuration
│   └── wsgi.py         # WSGI application
├── servicing/           # Loan servicing app (Core functionality)
│   ├── models.py       # RelatedParty, Loan, PaymentRequest, PaymentHistory
│   ├── serializers.py  # REST API serializers
│   ├── views.py        # API views and business logic
│   └── urls.py         # Servicing URL patterns
├── users/               # User authentication app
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
├── requirements.txt    # Python dependencies
└── db.sqlite3          # SQLite database
```

## Setup Instructions

The project is already set up with a virtual environment and all dependencies installed.

### Create a Superuser (Admin)

The application will be available at: `http://127.0.0.1:8000/`

## Available URLs

### User Authentication
- `/` - Home page (requires login)
- `/login/` - User login
- `/register/` - User registration
- `/logout/` - User logout
- `/admin/` - Django admin interface

### Servicing API Endpoints
- `/api/related-parties/` - Manage related parties (contacts)
- `/api/loans/` - Manage loans
- `/api/payment-requests/` - Create and manage payment requests
- `/api/payment-history/` - View payment history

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

## Database Models

### RelatedParty
- Contact information for loan-associated parties
- Fields: first_name, last_name, email, phone, user (ForeignKey)

### Loan
- Fields: loan_number, approved_amount, disbursed_amount, outstanding_amount, loan_payment_amount, payment_due_date, contact (ForeignKey to RelatedParty)

### PaymentRequest
- Fields: payment_implementation, payment_mode, payment_amount, status, payment_frequency, loan (ForeignKey), payment_date, next_payment_date, request_raised_by (ForeignKey to User)

### PaymentHistory
- Fields: payment_amount, processed_at, payment_request (ForeignKey), loan (ForeignKey)

## Next Steps

1. Create a superuser to access the admin panel
2. Run the development server: `python manage.py runserver`
3. Visit `http://127.0.0.1:8000/register/` to create a user account
4. Use the API endpoints to manage loans and payments
5. Access the admin panel to view and manage all data

## Technologies Used

- **Django** - Web framework
- **Django REST Framework** - API development
- **SQLite** - Database
- **UUID** - Secure identification for all models
