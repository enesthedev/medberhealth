<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/assets/medber-health-dark.png">
    <img src="public/media/medber-health.png" alt="MED-BER Health logo" width="160">
  </picture>
</p>

<h1 align="center">MED-BER Health</h1>

<p align="center">
  Website and admin panel for MED-BER Health Services, built with Laravel, Inertia and React.
</p>

<p align="center">
  <a href="#features">Features</a> ·
  <a href="#tech-stack">Tech stack</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#testing-and-code-quality">Testing</a> ·
  <a href="#project-structure">Project structure</a>
</p>

This repository holds the MED-BER Health website. The public site is a React app served through Inertia, and content is managed in a Filament admin panel. The project is at an early stage: the public home page is still a placeholder.

## Features

- **Admin panel** at `/admin`, built with Filament. It uses the MED-BER Health logo, a purple theme, top navigation and light mode only.
- **English and Turkish.** Locales come from `mcamara/laravel-localization`, and the admin panel has a language switcher with flags. Admin translations live in `lang/en` and `lang/tr`.
- **Authentication** through Laravel Fortify: registration, password reset, email verification and two-factor authentication.
- **Type-safe routes** in the frontend through Laravel Wayfinder.

## Tech stack

| Layer | Tools |
|---|---|
| Backend | PHP 8.2+, Laravel 12, Laravel Fortify |
| Admin | Filament 4, Filament Language Switch |
| Frontend | Inertia 2, React 19, TypeScript, Tailwind CSS 4, Radix UI, Vite 7 |
| Tests | Pest 4 |
| Code style | Laravel Pint, ESLint, Prettier |

CI runs on PHP 8.4 and Node 22.

## Getting started

### Requirements

- PHP 8.2 or newer and Composer
- Node.js and npm (a `bun.lock` is also committed)
- A database. Laravel defaults to SQLite when `DB_CONNECTION` is not set; `.env.example` also holds MySQL-style settings.

### Install

The `setup` script installs PHP and Node dependencies, creates `.env` from `.env.example`, generates the app key, runs migrations and builds the frontend:

```bash
composer run setup
```

### Environment

Settings worth checking in `.env`:

| Variable | Purpose |
|---|---|
| `APP_NAME` | Defaults to `MED-BER Health` |
| `APP_URL` | Base URL of the site |
| `APP_LOCALE`, `APP_FALLBACK_LOCALE` | Default language (`en`) |
| `DB_CONNECTION`, `DB_*` | Database connection |
| `DEEPL_API_KEY` | DeepL API key, empty by default |
| `MAIL_*` | Mail delivery, `log` by default |

Sessions, cache and queues use the database driver by default.

### Run in development

Starts the Laravel server, queue worker, log viewer (Pail) and Vite together:

```bash
composer run dev
```

With server-side rendering:

```bash
composer run dev:ssr
```

### Build

```bash
npm run build       # client bundle
npm run build:ssr   # client and SSR bundles
```

## Testing and code quality

```bash
composer run test       # Pest test suite
vendor/bin/pint         # PHP code style
npm run lint            # ESLint (with --fix)
npm run format          # Prettier on resources/
npm run format:check    # Prettier check only
npm run types           # TypeScript type check
```

GitHub Actions runs the linters (`.github/workflows/lint.yml`) and the test suite (`.github/workflows/tests.yml`) on pushes and pull requests to `main` and `develop`.

## Project structure

```text
app/Providers/AdminPanelProvider.php   Filament admin panel
app/Providers/FortifyServiceProvider.php
app/Actions/Fortify/                   Registration and password actions
resources/js/pages/                    Inertia React pages
resources/css/filament/admin/          Admin panel theme
config/laravellocalization.php         Supported locales (en, tr)
lang/                                  Translations
public/media/                          Logo and flag images
```
