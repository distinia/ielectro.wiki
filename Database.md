# Database

Each data-owning app has `CREATE DATABASE` in `database/0-bootstrap.sql` and extra numbered SQL files. `www` has no schema.

| App | Database | SQL |
| --- | --- | --- |
| Account | `ielectro_account` | `account/database/` |
| Dyscover | `ielectro_dyscover` | `dyscover/database/` |
| Admin | `ielectro_admin` | `admin/database/` |

`Nesh\Schema` holds quoted table names so queries can join across schemas (Admin team rows join Account users).

## Install

On first boot, `App` runs every `*.sql` in natural order, then writes `{app}/.booted` (gitignored). Re-run with:

```bash
php nesh/cli/nesh install
```

`php nesh/cli/nesh database …` renames a schema inside a deploy folder.

## Backup

`Nesh\Backup` writes `{app}/backup/YYYY-MM-DD.sql` once per day (web request or CLI) and deletes files older than seven days.

```bash
php nesh/cli/nesh backup
```

Dumps are gitignored. Apache returns 403 for `/backup`.

## Access

`Nesh\Query` uses mysqli prepared statements. Connection settings: `DB_HOST`, `DB_USER`, `DB_PASS` in `nesh/src/autoload.php`.
