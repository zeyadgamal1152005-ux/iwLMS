# iwLMS

Learning management system built with Laravel, Inertia.js, and Vue 3.

## Stack

- Laravel 13
- Inertia.js + Vue 3
- Laravel Fortify (authentication)
- SQLite (local development)

## Setup

```bash
composer install
cp .env.example .env
php artisan key:generate
touch database/database.sqlite
php artisan migrate
npm install
npm run build
```

## Development

On Windows:

```bash
composer run dev
```

Then open [http://localhost:8000](http://localhost:8000).
