# newSmart — Learning Platform and Bookstore

A Laravel platform for an online learning service and a book store: courses, tutorials, videos, exams and packages for students, plus books and orders with delivery agents, and MyFatoorah as the payment gateway. Laravel 10 with JWT.

## What it does

- Landing page with teachers, grades and course packages.
- Students: subscription to courses and packages, exams, tutorials and videos with comments.
- Teachers and groups, managed from the dashboard.
- Book store: books, carts, orders, order items and order payments.
- Delivery agents (mandub): their orders, moving an order to current, then completed, and their book quantities.
- Payments through MyFatoorah (`FatoorahController`, `MyFatoorahController`, `/payment/myfatoorah` and `/payment/callback`).
- Site settings, contacts and a 404 fallback.

## Tech stack

- PHP 8.1+, Laravel 10
- MySQL (see `.env.example`)
- JWT authentication with `tymon/jwt-auth` (Sanctum is installed too)
- Blade views with Vite/Tailwind
- MyFatoorah payment gateway
- `laravel-echo-server` for broadcasting

## Main models

`Course`, `Exam`, `Tutorial`, `Video`, `VideoComment`, `Package`, `PackageCourse`, `UserCourse`, `UserPackage`, `Book`, `BookCart`, `CartItem`, `Order`, `OrderBookDetail`, `OrderBookItem`, `OrderPayment`, `MandubBook`, `MandubCity`, `TargetBook`, `TermOne`, `TermTow`, `Grade`, `Group`, `Teacher`, `City`, `Contact`, `Sitesetteings`

## Getting started

```bash
composer install
cp .env.example .env
php artisan key:generate
php artisan jwt:secret
# set the DB_* values in .env
php artisan migrate
npm install
npm run build
php artisan serve
```

## Main API routes

| Method | Endpoint | Description |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | Account and token |
| GET | `/api/auth/subscription/{user}` | A user's subscriptions |
| GET | `/api/teacher/index` | Teachers |
| GET | `/api/mandub/orders/{mandub}` | Delivery agent orders |
| POST | `/api/order/current/to/complate/{order}` | Mark an order completed |
