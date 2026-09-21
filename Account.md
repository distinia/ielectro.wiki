# Account

Identity provider at [account.ielectro.com](https://account.ielectro.com). Folder: `account/`. Database: `ielectro_account`.

## Purpose

Register, sign in, Google OAuth, profile, avatar, sessions, email verification, password recovery. Every other app trusts this session.

## Structure

- `pages/` — login, create, home, profile, security, …
- `api/` — `user`, `sessions`, `oauth`, `recovery`, `verification`, `availability`, `avatar`, `activity`, `services`, `guest-guard`
- `assets/avatars/` and brand defaults

## Platform

Cookie and `Identity` are documented in [Authentication](Authentication.md). `GuestGuard` sends signed-in users away from guest pages.

Public APIs: `oauth/google`, `recovery`, `recovery/reset`, `availability`, plus `POST /api/sessions` and `POST /api/user`.

## Database

`accounts`, `account_sessions`, plus verification/recovery/activity tables in `account/database/0-bootstrap.sql`.

Avatars are files, not blobs. Other apps never write passwords; they only read `account_id` from the session.
