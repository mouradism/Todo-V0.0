# Todo App

A simple Todo web application built with [Laravel 5.4](https://laravel.com/docs/5.4), featuring user authentication and a MySQL-backed todo list.

## Features

- User registration and authentication (login / register / password reset)
- Create new todo items
- Todo model with completion status tracking
- Frontend assets powered by Vue.js 2 and Bootstrap 3

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Framework | Laravel 5.4 |
| Language | PHP ≥ 5.6.4 |
| Database | MySQL |
| Frontend | Vue.js 2, Bootstrap 3, jQuery 3 |
| Build tool | Laravel Mix (Webpack) |

## Prerequisites

- PHP ≥ 5.6.4
- [Composer](https://getcomposer.org/)
- Node.js & npm
- MySQL

## Getting Started

```bash
# 1. Navigate to the application directory
cd Todos0

# 2. Install PHP dependencies
composer install

# 3. Copy the environment file and generate an application key
cp .env.example .env
php artisan key:generate

# 4. Configure your database credentials in .env
#    DB_DATABASE=your_database
#    DB_USERNAME=your_username
#    DB_PASSWORD=your_password

# 5. Run database migrations
php artisan migrate

# 6. Install JavaScript dependencies
npm install

# 7. Compile frontend assets
npm run dev
```

## Running the Application

```bash
php artisan serve
```

The application will be available at `http://localhost:8000`.

## Running Tests

```bash
cd Todos0
vendor/bin/phpunit
```

## Project Structure

```
Todo-V0.0/
└── Todos0/              # Main Laravel application
    ├── app/
    │   ├── Http/
    │   │   └── Controllers/
    │   │       └── pagescontroller.php
    │   ├── Todo.php     # Todo Eloquent model
    │   └── User.php     # User Eloquent model
    ├── database/
    │   └── migrations/  # Database schema (users, todos)
    ├── resources/
    │   └── views/       # Blade templates
    ├── routes/
    │   └── web.php      # Application routes
    ├── .env.example     # Environment configuration template
    └── artisan          # Laravel CLI
```

## Routes

| Method | URI | Description |
|--------|-----|-------------|
| GET | `/` | Welcome / home page |
| GET | `/new` | New todo page |
| GET | `/login` | Login page |
| GET | `/register` | Registration page |

## License

This project is open-sourced software.
