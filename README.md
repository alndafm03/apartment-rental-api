# Apartment Rental API

A Laravel backend for apartment listings, rental bookings and communication between renters and property owners.

## Features
- Registration, login and token-authenticated profile management.
- Apartment browsing, filtering and listing management.
- Booking requests, owner approval/rejection and reviews.
- Favorites, booking-related messages and administrative user management.

## Technology stack
PHP 8.2+, Laravel 12, Sanctum, Jetstream, Livewire and Vite.

## Getting started
Install Composer, PHP, Node.js and a local database, then run:

```bash
git clone https://github.com/alndafm03/apartment-rental-api.git
cd apartment-rental-api
composer install
cp .env.example .env
php artisan key:generate
```

Configure the database in `.env` (create the SQLite file if using SQLite), then run:

```bash
php artisan migrate
npm install
npm run build
php artisan serve
```

## API and architecture
See [API routes](routes/api.php) for endpoint definitions and middleware. Controllers are in `app/Http/Controllers`, models in `app/Models`, and migrations in `database/migrations`.

```bash
php artisan route:list --path=api
php artisan test
```

## Status
Development project. Deployment readiness and test coverage have not been independently verified. Keep environment credentials out of version control.
