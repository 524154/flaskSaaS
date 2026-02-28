# CLAUDE.md — flaskSaaS Codebase Guide

A Flask-based SaaS boilerplate providing user authentication, email confirmation,
password reset, Stripe payments, an admin panel, and structured logging.

---

## Repository Structure

```
flaskSaaS/
├── app/                        # Main application package
│   ├── __init__.py             # App factory: extensions wired up here
│   ├── models.py               # SQLAlchemy models (User)
│   ├── admin.py                # Flask-Admin panel setup
│   ├── logger_setup.py         # structlog + RotatingFileHandler setup
│   ├── config_common.py        # Shared config values (base)
│   ├── config_dev.py           # Development config (DEBUG=True)
│   ├── config_prod.py          # Production config (DEBUG=False)
│   ├── config.py               # Symlink → config_dev.py or config_prod.py (git-ignored)
│   ├── app.db                  # SQLite database file (git-ignored)
│   ├── forms/
│   │   ├── __init__.py
│   │   └── user.py             # WTForms: SignUp, Login, Forgot, Reset + Unique validator
│   ├── views/
│   │   ├── __init__.py
│   │   ├── main.py             # Public routes: /, /map, /map/refresh, /contact
│   │   ├── user.py             # User blueprint + payment routes
│   │   └── error.py            # Error handlers: 403, 404, 410, 500
│   ├── toolbox/
│   │   ├── __init__.py
│   │   └── email.py            # Async email sender (threads)
│   ├── templates/
│   │   ├── layout.html         # Base template (navbar, flash messages, footer)
│   │   ├── macros.html         # Jinja2 macros: nav_link, render_field
│   │   ├── index.html
│   │   ├── map.html            # Leaflet JS map example
│   │   ├── contact.html
│   │   ├── error.html
│   │   ├── user/               # signup, signin, account, forgot, reset, buy, charge
│   │   ├── email/              # confirm.html, reset.html (email bodies)
│   │   └── admin/              # Flask-Admin template overrides
│   └── static/
│       ├── css/custom.css
│       └── img/                # favicon etc.
├── nginx/
│   ├── Dockerfile
│   └── sites-enabled/          # Nginx virtual host config (proxies to gunicorn :8000)
├── manage.py                   # Flask-Script CLI: initdb, dropdb, runserver, shell
├── requirements.txt            # Pinned Python dependencies
├── Makefile                    # install / dev / prod targets
├── Dockerfile                  # App container (phusion/baseimage)
├── docker-compose.yml          # web + nginx services
├── activity.log                # Log output (git-ignored)
├── .gitignore                  # *.db, *.log, *.pyc, config.py
└── .pylintrc                   # Pylint config (max-line=100, ignore flask_sqlalchemy)
```

---

## Key Conventions

### Python / Flask patterns
- **Application factory style is not used.** The `app` object is created once in
  `app/__init__.py` and imported everywhere — keep this pattern.
- **Blueprints:** Only `userbp` (prefix `/user`) exists. Main and error views are
  registered directly on the `app` object. Follow this split when adding features:
  new resource-level Blueprints belong in `app/views/`.
- **`flask.ext.*` import style** is used throughout (e.g. `from flask.ext.login import …`).
  This is deprecated in Flask ≥ 0.11 but matches the pinned Flask 0.10.1. Do not
  "fix" these imports without also upgrading Flask.
- **Email is primary key.** `User.email` is the primary key and the Flask-Login
  `user_loader` looks up users by email, not integer ID. `get_id()` returns
  `self.email`.
- **Password hashing:** Use the `User.password` setter (calls bcrypt internally).
  Never write directly to `_password`.
- **Forms:** All WTForms classes live in `app/forms/`. Use the `Unique` validator
  class for database-level uniqueness checks. Use `m.render_field()` macro in
  templates for consistent field rendering.
- **Flash message categories:** Use `'positive'` for success and `'negative'` for
  errors — these map to Semantic UI CSS classes.

### Configuration
- Config is environment-switched via a **symlink**: `app/config.py` → `config_dev.py`
  or `config_prod.py`. Never import from the named env files directly; always import
  from `app.config`.
- Both env configs inherit from `config_common.py` via `from app.config_common import *`.
- `config.py` is git-ignored; ensure it is recreated by running `make dev` or
  `make prod` after cloning.

### Logging
- Use `from app.logger_setup import logger` (not `app.logger` directly).
- The logger is a `structlog` wrapper that outputs JSON with timestamp, level,
  session_id, and ip_address fields.
- Log levels: `logger.debug`, `.info`, `.warning`, `.error`, `.critical`.
- Incremental binding pattern: `log = logger.new(…)`, `log = log.bind(…)`, `log.info(…)`.

### Templates
- All templates extend `layout.html`.
- Import macros at the top: `{% import "macros.html" as m %}` (already in layout).
- Child templates override the `{% block content %}` block.
- Navigation links use `m.nav_link(endpoint, text)` — active tab detection is
  automatic via `request.endpoint`.

### Static files
- CSS lives in `app/static/css/` and is referenced via `url_for('static', …)`.
- Frontend libraries (jQuery, Semantic UI) are loaded from CDN in `layout.html`.
- Leaflet JS is loaded inline in `map.html` for the map example only.

---

## Routes Reference

### Public routes (`app/views/main.py`)
| Method | URL | Description |
|--------|-----|-------------|
| GET | `/` `/index` | Home page |
| GET | `/map` | Leaflet map demo |
| POST | `/map/refresh` | Returns random JSON points for map |
| GET | `/contact` | Contact page |

### User routes (`app/views/user.py` — Blueprint `userbp`, prefix `/user`)
| Method | URL | Auth required | Description |
|--------|-----|---------------|-------------|
| GET/POST | `/user/signup` | No | Registration + email confirmation |
| GET | `/user/confirm/<token>` | No | Email confirmation link |
| GET/POST | `/user/signin` | No | Login |
| GET | `/user/signout` | No | Logout |
| GET | `/user/account` | Yes | Account page |
| GET/POST | `/user/forgot` | No | Request password reset email |
| GET/POST | `/user/reset/<token>` | No | Submit new password |
| GET | `/user/pay` | Yes | Stripe checkout page |
| POST | `/user/charge` | Yes | Process Stripe charge |

### Payment webhook routes (`app/views/user.py` — on `app` directly)
| Method | URL | Description |
|--------|-----|-------------|
| GET/POST | `/api/payFail` | Stripe webhook: set `user.paid = 0` |
| GET/POST | `/api/paySuccess` | Stripe webhook: set `user.paid = 1` |

### Admin panel
- Accessible at `/admin/` with HTTP Basic Auth (credentials in `config.py`).
- Provides model CRUD for `User` and file browser for `static/`.

### Error handlers (`app/views/error.py`)
- 403, 404, 410, 500 — all render `error.html` with a message string.

---

## Data Model

### `User` (`app/models.py`, table: `users`)
| Column | Type | Notes |
|--------|------|-------|
| `email` | String | **Primary key** |
| `first_name` | String | |
| `last_name` | String | |
| `phone` | String | |
| `confirmation` | Boolean | True after email confirmed |
| `paid` | Boolean/Int | True after successful Stripe charge |
| `_password` | String | bcrypt hash; access via `.password` property |

**Computed property:** `full_name` → `"{first_name} {last_name}"`

---

## Development Setup

```bash
# 1. Install dependencies
make install          # pip install -r requirements.txt

# 2. Symlink dev config
make dev              # creates app/config.py -> config_dev.py

# 3. Create the database
python manage.py initdb

# 4. Run the dev server
python manage.py runserver
# App available at http://localhost:5000
```

### Management commands (`manage.py`)
```bash
python manage.py initdb      # Create all DB tables (safe to re-run)
python manage.py dropdb      # Drop all DB tables (prompts for confirmation)
python manage.py runserver   # Dev server (port 5000, debug=True)
python manage.py shell       # Python REPL with app context
python manage.py -?          # List all commands
```

---

## Production Deployment

Uses Docker Compose with two services:

```bash
# Build and start
docker-compose up --build

# Production config symlink (set inside container or pre-build)
make prod    # app/config.py -> config_prod.py
```

- **web** service: gunicorn with 2 workers on port 8000
- **nginx** service: reverse proxy on port 80, forwards to `web:8000`
- Nginx config: `nginx/sites-enabled/api.openbikes.co`

---

## Security Notes for Developers

> These are known issues in the boilerplate that must be addressed before production use:

1. **Hardcoded Stripe test keys** in `app/views/user.py` — move to environment
   variables or `config.py`.
2. **Weak `SECRET_KEY`** (`'houdini'` in both dev and prod configs) — replace with a
   strong random value, especially in production.
3. **Default admin credentials** (`admin` / `pa$$word`) in `config_common.py` —
   change before deploying.
4. **Gmail credentials** are in the config files — use environment variables or a
   secrets manager instead.
5. **Webhook endpoints** (`/api/payFail`, `/api/paySuccess`) have no Stripe signature
   verification — add `stripe.WebhookSignature.verify_header` before production.

---

## Dependency Notes

All packages are pinned in `requirements.txt` to old versions (Flask 0.10.1, etc.).
Notable implications:

- `flask.ext.*` import style is used and is correct for Flask 0.10.
- `Flask-Script` manages CLI commands; in Flask 1.0+ this would be replaced by
  built-in `flask.cli`.
- No test framework is installed or configured.
- `Flask-DebugToolbar` is active in dev (toggled by `DEBUG=True`).

---

## Adding New Features

1. **New page/route:** Add view function to `app/views/main.py` (or a new Blueprint
   in `app/views/`), create a template extending `layout.html`, and register the
   Blueprint in `app/__init__.py` if applicable.
2. **New form:** Add a WTForms class to `app/forms/user.py` (or a new file in
   `app/forms/`). Use `m.render_field()` in the template.
3. **New DB model:** Add the class to `app/models.py`, import it in `app/__init__.py`,
   and run `python manage.py initdb` to create the table.
4. **New email template:** Add HTML file to `app/templates/email/`, render with
   `render_template()`, and send via `toolbox.email.send()`.
5. **New admin view:** Register with `admin.add_view(ModelView(MyModel, db.session))`
   in `app/admin.py`.
