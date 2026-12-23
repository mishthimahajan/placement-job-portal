# Placement Job Portal

A full-stack web application project for a job and application tracking portal, initialized as part of a Full-Stack Web Development Internship.

## Technology Stack

- Backend: Laravel / PHP
- Frontend: Vue 3, Inertia.js, Tailwind CSS
- Database: MySQL (planned/configured)
- Build tool: Vite
- Version control: Git and GitHub

## Prerequisites

- PHP 8.3 or compatible version supported by the installed Laravel release
- Composer
- Node.js 18+ (use a version supported by the installed Vite release)
- MySQL
- Git

## Local Setup

1. Clone the repository.
2. Install PHP dependencies:

   `composer install`

3. Install JavaScript dependencies:

   `npm install`

4. Copy `.env.example` to `.env` and configure local environment variables.
5. Generate the application key:

   `php artisan key:generate`

6. Configure your local database in `.env`.
7. Run migrations:

   `php artisan migrate`

8. Build frontend assets:

   `npm run build`

9. Start the Laravel development server:

   `php artisan serve`

For frontend development with hot reload, use `npm run dev` in a separate terminal.

## Environment Configuration

Never commit `.env`, credentials, API keys, or real user data. Use `.env.example` as a sanitized configuration template. Use synthetic data for development and testing.

## Verification

The Vite production build completed successfully in the local development environment. Run the PHP dependency and database checks before declaring the complete application verified.

## Development Workflow

- `main`: baseline project branch
- `develop`: integration branch
- `feat/w1-project-bootstrap`: Week 1 project setup and documentation

Use focused commits and pull requests for changes.