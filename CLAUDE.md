# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Status

This is a freshly generated Rails 8.1 application (`Forms` module, see `config/application.rb`). `app/` contains only the default `ApplicationController` / `ApplicationRecord` and PWA/layout views — no domain models, controllers, routes (besides `/up` health check), or migrations exist yet. Treat additions as greenfield.

## Stack

- **Ruby 3.4.6**, **Rails ~> 8.1.3**, loads `config.load_defaults 8.1`.
- **SQLite** for all environments. Production uses four separate SQLite databases (`primary`, `cache`, `queue`, `cable`) under `storage/` — see `config/database.yml`. Migrations for the auxiliary DBs live in `db/cache_migrate`, `db/queue_migrate`, `db/cable_migrate` (only `*_schema.rb` files exist today).
- **Solid Cache / Solid Queue / Solid Cable** back `Rails.cache`, Active Job, and Action Cable. No Redis.
- **Hotwire** (turbo-rails + stimulus-rails) with **importmap-rails** (no Node bundler) and **Propshaft** asset pipeline. JS lives in `app/javascript/`, served via importmaps configured in `config/importmap.rb`.
- **Puma** + **Thruster** (HTTP caching/compression in front of Puma in production).
- **Kamal** for Docker-based deploys (`config/deploy.yml`, `.kamal/`, `Dockerfile`).

## Commands

```bash
bin/setup                    # bundle install + db:prepare + log/tmp clear, then exec bin/dev
bin/setup --skip-server      # same but don't start the server
bin/dev                      # start the dev server (alias for bin/rails server)
bin/rails console            # Rails console
bin/rails db:prepare         # create/migrate primary DB (use db:reset to drop+recreate)
bin/rails test               # run unit/integration tests (minitest, runs in parallel)
bin/rails test test/models/foo_test.rb            # single file
bin/rails test test/models/foo_test.rb:42         # single test at line 42
bin/rails test:system        # system tests (Capybara + Selenium); not run by default in bin/ci
bin/rubocop                  # lint (rubocop-rails-omakase ruleset)
bin/rubocop -A               # auto-fix
bin/brakeman                 # static security analysis
bin/bundler-audit            # gem CVE audit
bin/importmap audit          # JS dependency audit
bin/jobs                     # run Solid Queue worker
bin/ci                       # run the full CI pipeline locally (see config/ci.rb)
```

`bin/ci` is the source of truth for what CI runs: setup → rubocop → bundler-audit → importmap audit → brakeman → `bin/rails test` → `db:seed:replant`. System tests are commented out there but DO run in `.github/workflows/ci.yml`.

## Testing notes

- Default test framework is **minitest** with `parallelize(workers: :number_of_processors)` and `fixtures :all` in `test/test_helper.rb` — fixtures in `test/fixtures/*.yml` are auto-loaded for every test.
- System tests use Capybara + selenium-webdriver; the CI workflow installs `libvips` and uploads `tmp/screenshots/` on failure.

## Conventions

- Style is enforced by `rubocop-rails-omakase` via `.rubocop.yml`. Run `bin/rubocop` before committing — CI fails on style violations.
- `config.autoload_lib(ignore: %w[assets tasks])` is on, so any `lib/*.rb` (outside `lib/assets` and `lib/tasks`) is autoloaded as part of the app.
