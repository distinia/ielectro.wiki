# Structure

Repository root:

```
ielectro/
├── nesh/          framework (PHP, CLI, icons, vendor)
├── account/       identity app
├── dyscover/      social / articles app
├── admin/         staff app
├── www/           public site
├── index.php      redirect to /www
└── Wiki/          this documentation
```

Every application folder follows the same layout:

| Path | Role |
| --- | --- |
| `index.php` | boot Nesh, set `publicApi`, `run()` |
| `pages/` | `{name}.html` templates |
| `scripts/{name}/index.js` | page module |
| `styles/{name}/index.css` | page stylesheet |
| `api/` | PHP classes in the app namespace |
| `database/` | numbered `.sql` bootstrap files |
| `assets/` | brand files and user uploads |
| `backup/` | daily SQL dumps (not served, not committed) |

Nesh itself:

| Path | Role |
| --- | --- |
| `nesh/src/` | `App`, `Api`, `Pages`, `Identity`, `Database`, … |
| `nesh/cli/` | `install`, `deploy`, `database`, `backup` |
| `nesh/scripts/`, `nesh/styles/`, `nesh/icon/` | shared UI |
| `nesh/vendor/` | Dompdf, GeoIP2 |

Apps are created in `autoload.php` with folder names `account`, `admin`, `dyscover`, `www`. There is no extra product app beyond these four.
