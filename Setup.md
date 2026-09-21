# Setup

## Requirements

- PHP 8.1+ with `mysqli`, `curl`, `gd`, `mbstring`, `fileinfo`, `openssl`
- MySQL 8 / MariaDB 10.4+
- Apache `mod_rewrite`
- Optional: FFmpeg (Dyscover media), local or remote LLM

## Hosts

```text
127.0.0.1  ielectro.com www.ielectro.com account.ielectro.com admin.ielectro.com dyscover.ielectro.com
```

Point each subdomain at the matching folder (`www`, `account`, `admin`, `dyscover`). `nesh` is not a vhost; apps include it from PHP.

## Config

Edit `nesh/src/autoload.php`:

```php
define('DB_HOST', 'localhost');
define('DB_USER', 'root');
define('DB_PASS', '');
define('COOKIE_DOMAIN', '.ielectro.com');
```

LLM (optional): `LLM_PROVIDER`, `LLM_BASE_URL`, `LLM_MODEL`, `LLM_API_KEY`.

Do not put secrets in frontend JS. `.env` files are gitignored; this tree uses PHP constants instead.

## Install and run

```bash
php nesh/cli/nesh install
```

First HTTP hit per app also installs SQL if `.booted` is missing.

Open `https://www.ielectro.com` (or your local vhost). Root `index.php` redirects to `/www` when used as a single docroot.

## Useful commands

```bash
php nesh/cli/nesh help
php nesh/cli/nesh install
php nesh/cli/nesh backup
php nesh/cli/nesh deploy https://www.example.com 1.0.0 --db my_ielectro
php nesh/cli/nesh database account new_account_db https://account.example.com
```

## Troubleshooting

- Blank/JSON 500: PHP error log; `display_errors` is off
- Cannot log in across apps: `COOKIE_DOMAIN` and hosts must share `.ielectro.com`
- Schema missing: delete `{app}/.booted` and run `install`, or hit the app once
- 403 on SQL: `/database` and `/backup` are blocked on purpose
- Local HTTP vs `COOKIE_SECURE true`: use HTTPS vhosts or expect cookies not to stick
