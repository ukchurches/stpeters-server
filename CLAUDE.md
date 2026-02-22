# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Layout

This is the Virtualmin-managed home directory for the `stpeters` server account. The application code lives in `public_html/`, which is its own nested git repository with its own `CLAUDE.md`.

- **`public_html/`** — Church service management web application (PHP/MySQL). See `public_html/CLAUDE.md` for full details.
- **`bin/php`** — Symlink to `/bin/php8.3`
- **`etc/php.ini`** — Per-account PHP 8.3 configuration
- **`cgi-bin/php8.3.cgi`** — PHP CGI handler for Apache
- **`logs/`** — Apache access/error logs (runtime, not tracked)
- **`tmp/`** — Temporary files (runtime, not tracked)

## Working in This Repository

Most development work happens inside `public_html/`. To work on the application, open that directory directly — it has its own git history and `CLAUDE.md` with architecture details.
