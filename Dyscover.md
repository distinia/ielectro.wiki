# Dyscover

Social and long-form content app at [dyscover.ielectro.com](https://dyscover.ielectro.com). Folder: `dyscover/`. Database: `ielectro_dyscover`.

## Purpose

Feed, explore, posts (image / video / audio / document), graphic articles, inbox, creator stats, and moderation.

## Structure

- `pages/` — home feed, explore, inbox, article, user, creator-center, …
- `scripts/article/` — graphic editor (blocks, templates, tables, media, source macros)
- `api/` — posts, feed, explore, articles, inbox, users, tags, templates, reports, moderation, AI helpers
- `assets/users/{id}/` — per-user media and article HTML

## Platform

Uses Nesh pages/API, Account sessions, and `dyscover_users.account_id`. Unsigned `/article/…` redirects to Account login (`?service=dyscover`). `publicApi` is empty: APIs need a session except Nesh’s built-in login/register exceptions (not used here).

Staff can change `role` and `status` from [Admin](Admin.md).

## API (selected)

`posts`, `feed`, `explore`, `articles`, `article-content`, `article-generate`, `article-knowledge`, `article-playbook`, `article-pdf`, `inbox`, `users`, `tags`, `templates`, `creator-center`, `activity`, `reports`, `moderation`, `avatar`.

AI calls go through `Nesh\AiClient` (`article-generate`, tag enricher, knowledge).

## Database

`dyscover_users`, tags, follows, posts and media, articles, inbox, activity, reports, banned terms (see `dyscover/database/*.sql`).

Uploads follow `UPLOAD_*` in `autoload.php`. Article placement rules live in the editor (`place.js`), not in SQL.
