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

## Explore the API locally

```mermaid
flowchart LR
    Browse[Browse apartments] --> Filter[Filter by city and price]
    Filter --> Select[Choose a listing]
    Select --> Request[Request a booking]
    Request --> Review[Owner review]
```

With a local database of sample listings, compare the public catalog with a filtered result:

```bash
base=http://127.0.0.1:8000/api
curl -H 'Accept: application/json' "$base/apartments"
curl -H 'Accept: application/json' -H 'Content-Type: application/json' \
  -d '{"rooms":2,"min_price":100,"max_price":500}' "$base/filter"
```

Expect a JSON array. Each match should have exactly two rooms and a price from 100 through 500, inclusive. An empty array means no listings matched. Add `city` or `province` for an exact location match.

| Method and path | Access | Purpose |
| --- | --- | --- |
| GET `/api/apartments` | Public | Browse listings |
| POST `/api/filter` | Public | Apply [listing filters](app/Http/Controllers/ApartmentController.php) |
| GET `/api/bookings` | Sanctum | View the renter's bookings |
| POST `/api/bookings` | Sanctum | Submit a booking request |

Use an issued Bearer token for authenticated calls. Keep real tenant and owner data out of demos.

## API and architecture
See [API routes](routes/api.php) for endpoint definitions and middleware. Controllers are in `app/Http/Controllers`, models in `app/Models`, and migrations in `database/migrations`.

```bash
php artisan route:list --path=api
php artisan test
```

## Status
Development project. Deployment readiness and test coverage have not been independently verified. Keep environment credentials out of version control.
