# Book Information App (Laravel)

A **Laravel** web application for managing book records with full **CRUD**, built around a resource controller.

## Features
- List, view, create, edit and delete books at `/book`.
- `Route::resource('/book', BookController::class)` with RESTful routes.
- Eloquent model and database migrations.
- Blade templates in `resources/views/books`.

## How to run
```bash
composer install
npm install && npm run build
cp .env.example .env
php artisan key:generate
php artisan migrate
php artisan serve
```
Then open `http://127.0.0.1:8000/book`.

## Skills
PHP · Laravel · Resource controllers · Eloquent ORM · Blade · MySQL · Vite

## Author
**Mohammad Sayeem Sadat Hossain** · MSc Artificial Intelligence, University of Jyväskylä · [GitHub](https://github.com/mohammadsayeemsadathossain)
