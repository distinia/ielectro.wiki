# Nesh

Nesh is the PHP 8 framework under `nesh/src`. It is not a public app; every vhost loads `nesh/src/autoload.php`.

## Boot

1. Constants (DB, cookies, uploads, LLM) in `autoload.php`
2. Autoload `Nesh\*` from `nesh/src/{kebab-case}.php`
3. `Request::start()` — errors off, security headers, CORS, CSRF cookie
4. Four `App` instances are constructed
5. First visit per app (no `.booted`) runs `Database::install()` on that app’s `database/` SQL
6. The vhost `index.php` calls `App::run()`
7. `Backup::daily()` writes today’s dump if missing
8. Path `api/…` → `Api::handle()`, otherwise `Pages::render()`

## Pages

`https://{app}/{page}` maps to `pages/{page}.html`. Missing files return HTML 404.

Nesh injects charset, viewport, favicon, canonical URL, `og:image`, `{page}` CSS/JS, and suffixes the title with the app name.

## Other pieces

- **Identity** — session cookie → `account_sessions` (see [Authentication](Authentication.md))
- **Api** — file name → class `AppNamespace\Service` (see [API](API.md))
- **Database / Query / Schema** — mysqli + named tables (see [Database](Database.md))
- **AiClient / AiConfig** — OpenAI-compatible chat (`nesh/src/ai-client.php`)
- **Image, Video, Audio, Pdf** — GD, FFmpeg, Dompdf
- **CLI** — `php nesh/cli/nesh {install|deploy|database|backup|help}`

Shared browser helpers live in `nesh/scripts/` and are bundled into `nesh/scripts/nesh.js` during `install`.
