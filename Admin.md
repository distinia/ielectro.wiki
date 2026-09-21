# Admin

Staff backoffice at [admin.ielectro.com](https://admin.ielectro.com). Folder: `admin/`. Database: `ielectro_admin`.

## Purpose

Operate careers, news, team, account moderation, and Dyscover reports. The public site consumes a few of the same APIs.

## Access

`admin/index.php` wraps pages with `AdminPages`, which calls `Admin\Access::requirePage()` before render. The signed-in Account user must have `team.status = active`.

## Features

- Accounts — inspect, suspend, ban (writes Dyscover user status)
- Careers — jobs and applications (CV files under `admin/assets/`)
- News — articles shown on www
- Team — roster on www `/team`
- Analytics — www page views
- Dyscover — moderation helpers

## Public API (no staff session)

Set in `admin/index.php` so www can fetch content:

- `news`
- `careers`
- `careers/apply`
- `team`
- `apps`

All other admin APIs need a staff session and CSRF.

## Nesh

Same page/API boot as other apps. Joins `ielectro_account.accounts` for names. See [Authentication](Authentication.md) and [Database](Database.md).
