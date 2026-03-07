# AVideo – Coding Agent Onboarding Guide

## Project Overview

**AVideo** is a self-hosted, open-source video streaming platform (similar to YouTube) that supports video hosting, transcoding, live streaming, subscriptions, pay-per-view, channel management, and monetization.

The platform consists of three main components:
- **Streamer** (`/`) – Core web application (video playback, user management, admin panel)
- **Encoder** – Separate service for video transcoding (runs on a separate server)
- **Live Server** – RTMP-based live streaming via Nginx with the RTMP module

---

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Backend language | PHP 7.3+ / 8.0+ |
| Database | MySQL 5.0+ / MariaDB |
| Web server | Apache 2.x with `mod_rewrite` |
| Cache | Memcached |
| Dependency manager (PHP) | Composer |
| Dependency manager (JS/CSS) | npm |
| Frontend CSS framework | Bootstrap 5 |
| JavaScript libraries | jQuery 4, Video.js 8, Socket.io |
| Testing framework | PHPUnit 9.6 |
| Containerization | Docker & Docker Compose |

---

## Repository Layout

```
/
├── admin/              # Admin panel pages and backend handlers
├── deploy/             # Docker entrypoints, Apache/Nginx configs, crontabs
│   ├── apache/         # Apache vhost configs and Docker entrypoint.sh
│   └── nginx/          # Nginx RTMP configs for the live server
├── feed/               # Feed generators: RSS, MRSS, Roku JSON, Vizio JSON
├── install/            # Installation wizard (web-based setup)
├── locale/             # Translation files for 20+ languages
├── objects/            # Core PHP classes + JSON API endpoints
│   ├── *.php           # Domain objects: Video, User, Category, Channel, etc.
│   └── *.json.php      # ~81 REST API endpoint files
├── plugin/             # 80+ optional plugins (payments, live, social login, AI…)
│   └── AVideoPlugin.php # Plugin loader / hook dispatcher
├── storage/            # Runtime data storage directory
├── tests/              # PHPUnit test suites
│   ├── Security/       # Security tests (SQL injection, XSS, auth, uploads)
│   └── Unit/           # Unit tests (FFmpeg helpers, notification logic)
├── updatedb/           # Incremental SQL migration files (v1.0 → v11.8)
├── vendor/             # Composer dependencies (do not edit)
├── view/               # Frontend templates, Bootstrap, Video.js, JS libraries
├── videos/             # Created at runtime; stores uploads + configuration.php
├── composer.json       # PHP dependencies and test scripts
├── package.json        # npm JS/CSS dependencies
├── phpunit.xml         # PHPUnit configuration
├── Dockerfile          # Main application container (Ubuntu 24.04, Apache, PHP)
├── Dockerfile.live     # Livestream server container (Nginx + RTMP module)
├── Dockerfile.mariadb  # Database container
├── docker-compose.yml  # Multi-container orchestration
└── env.example         # Environment variable template
```

---

## Setting Up the Development Environment

### Option A – Docker (Recommended)

```bash
cp env.example .env          # Copy and customize as needed
docker-compose up -d         # Start all containers
```

Services started by `docker-compose up -d`:
| URL | Service |
|-----|---------|
| `http://localhost` or `https://localhost:443` | AVideo application |
| `rtmp://localhost:1935` | RTMP live ingest |

> **phpMyAdmin** is defined in a separate file (`docker-compose-phpmyadmin.yml`). To start
> it alongside the main stack, run:
> ```bash
> docker-compose -f docker-compose.yml -f docker-compose-phpmyadmin.yml up -d
> ```
> phpMyAdmin will then be available at `http://localhost:8081` (main DB) and
> `http://localhost:8082` (encoder DB).

### Option B – Manual (Ubuntu 20.04 / 22.04 / 24.04)

1. Install LAMP stack, FFmpeg, yt-dlp, and php-memcached.
2. Run the web-based installer at `http://your-server/install/`.
3. After installation `videos/configuration.php` is generated with DB credentials and site settings.

### PHP Dependencies

```bash
composer install
```

> A post-install patch is applied automatically (see the `apply-patches` script in
> `composer.json`) to fix a PHP 8 compatibility issue in the PayPal SDK.

### JavaScript / CSS Dependencies

```bash
npm install
```

---

## Key Configuration

| File | Purpose |
|------|---------|
| `env.example` / `.env` | Docker environment (ports, DB credentials, TLS, resource limits) |
| `videos/configuration.php` | Generated at install time; stores DB connection details and site-wide settings |
| `phpunit.xml` | PHPUnit configuration; bootstrap at `tests/bootstrap.php` |
| `.htaccess` | Apache URL rewriting and caching rules |
| `deploy/my.cnf` | MySQL/MariaDB tuning parameters |

---

## Linting

Only PHP is linted in CI. There is no JavaScript linter configured.

**PHP syntax lint (mirrors CI – lints `index.php` plus key project directories):**
```bash
php -l index.php && find admin feed install locale objects view \( -name "*.php" -o -name "*.phtml" \) | xargs php -l
```

**Validate `composer.json`:**
```bash
composer validate --no-check-publish
```

CI runs the lint check on PHP 8.1, 8.2, and 8.3 on every push and pull request
(`.github/workflows/validate.yml`).

---

## Running Tests

### Install dependencies first

```bash
composer install
```

### Run all tests

```bash
composer test
# or equivalently:
php vendor/bin/phpunit
```

### Run specific suites

```bash
# Security tests only (these are treated as critical – failures block CI)
php vendor/bin/phpunit tests/Security/ --no-coverage --colors=never

# Unit tests only (failures are non-blocking in CI via continue-on-error)
php vendor/bin/phpunit tests/Unit/ --no-coverage --colors=never

# Filter to a single test class or method
composer run test:filter -- --filter=XSSTest

# Generate HTML coverage report (PHP 8.3 + Xdebug required)
composer run test:coverage
```

### Test structure

| Directory | Contents |
|-----------|----------|
| `tests/Security/` | `AuthorizationTest`, `InputSanitizationTest`, `SQLInjectionTest`, `UploadSecurityTest`, `VideoPermissionsTest`, `XSSTest` |
| `tests/Unit/` | `FunctionsFFMPEGTest`, `NotifyFFmpegTest` |
| `tests/bootstrap.php` | Mock classes (`Video`, `User`, `AVideoPlugin`, etc.) used when the real DB/environment is unavailable |
| `tests/TestCase.php` | Base test case class |

> **Note:** The Security tests must pass. Unit tests are allowed to fail in CI
> (`continue-on-error: true`).

---

## CI/CD Pipelines (`.github/workflows/`)

| Workflow | Trigger | What it does |
|----------|---------|-------------|
| `validate.yml` | Every push & PR | PHP lint + `composer validate` on PHP 8.1/8.2/8.3 |
| `tests.yml` | Push/PR to `master`, `main`, `develop` | PHPUnit Security (critical) + Unit tests on PHP 8.1/8.2/8.3; uploads coverage to Codecov on PHP 8.3 |
| `docker-image.yml` | Push/PR to `master` | Builds and pushes Docker image to DockerHub (multi-platform) |
| `codeql.yaml` | Push & PR | CodeQL security analysis |
| `depsreview.yaml` | PR | Dependency review |
| `dependabotautomerge.yml` | Dependabot PRs | Auto-merges all Dependabot PRs (major, minor, and patch updates) |
| `stale.yml` | Schedule | Marks/closes stale issues and PRs |

---

## Adding New Features

### Adding a PHP API endpoint

Create `/objects/<name>.json.php`. Follow the pattern of existing endpoints: authenticate the user via `User::isLogged()` or `User::isAdmin()`, perform the operation, and return a JSON response.

### Adding a plugin

Use the scaffold generator by navigating in your browser (while logged in as an admin) to:

```
http://your-server/CreatePlugin/
```

This creates a new directory under `/plugin/<PluginName>/` with the required PHP class that extends `AVideoPlugin` and implements the relevant hook methods (e.g., `getHeadCode`, `onNewVideo`, `afterNewVideo`).

### Database migrations

Add a new SQL file in `/updatedb/` following the naming convention `updateDb.v<version>.sql`. The install wizard picks these up automatically.

---

## Known Gotchas / Errors Encountered

1. **PayPal SDK PHP 8 incompatibility** – The `paypal/rest-api-sdk-php` library uses
   `sizeof($v) <= 0 && is_array($v)`, which is valid syntax but can trigger a `TypeError`
   in PHP 8 when `$v` is not an array or `Countable` because `sizeof()` is evaluated
   before the `is_array()` guard. The `composer.json` post-install script automatically
   patches this with `sed` (reordering to `is_array($v) && sizeof($v) <= 0`). Do not
   remove or alter the `apply-patches` script.

2. **`videos/configuration.php` missing in test environments** – The test bootstrap
   (`tests/bootstrap.php`) defines mock constants and classes so that tests can run
   without a real database or the configuration file. Always use the mock classes from
   `tests/bootstrap.php` when writing new tests.

3. **`vendor/` and `node_modules/` must not be committed** – These directories are
   already listed in `.gitignore`. Always run `composer install` and `npm install` locally
   before running any tests or lint.

4. **`videos/` directory is runtime-generated** – It is not present in the repository. In
   production it is created during installation. Do not rely on it existing in a clean
   checkout.

5. **Two separate databases** – The encoder uses a distinct database (`avideo_encoder`)
   from the main application (`avideo`). The Docker Compose file starts two separate
   MariaDB containers.

6. **Apache `mod_rewrite` required** – The `.htaccess` relies on URL rewriting. Make sure
   `AllowOverride All` is set for the document root and that `mod_rewrite` is enabled.

---

## Security Considerations

- Security tests (`tests/Security/`) cover SQL injection, XSS, authorization, input
  sanitization, and upload security. These are **mandatory** and must pass on every PR.
- All user input must be sanitized; the codebase uses `htmlpurifier` via
  `ezyang/htmlpurifier` for HTML sanitization.
- API endpoints check authentication via `User::isLogged()` / `User::isAdmin()` before
  performing any sensitive operation.
- Never commit credentials or secrets. The `.env` file (derived from `env.example`) holds
  secrets and must not be committed.

---

## Useful Commands Reference

```bash
# Validate PHP syntax (mirrors CI – lints index.php plus key project directories)
php -l index.php && find admin feed install locale objects view \( -name "*.php" -o -name "*.phtml" \) | xargs php -l

# Install PHP dependencies (with vendor patch)
composer install

# Install JS/CSS dependencies
npm install

# Run all tests
composer test

# Run security tests only
php vendor/bin/phpunit tests/Security/ --no-coverage

# Run unit tests only
php vendor/bin/phpunit tests/Unit/ --no-coverage

# Filter tests by name
php vendor/bin/phpunit --filter XSSTest

# Start Docker environment
docker-compose up -d

# Rebuild Docker containers after Dockerfile changes
docker-compose up -d --build

# View logs of the main container
docker-compose logs -f avideo
```
