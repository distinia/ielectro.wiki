# Authentication

Identity lives in **Account**. Other apps only read the session.

## Session

1. Login (`POST /api/sessions`) or Google OAuth stores a random token.
2. The SHA-256 hash is saved on `ielectro_account.account_sessions`.
3. Cookie `session_token` is issued for `COOKIE_DOMAIN` (`.ielectro.com`), `HttpOnly`, `Secure`, `SameSite=Lax`.
4. `Nesh\Identity` loads `account_id` / `username` if the row is unrevoked and unexpired, then slides `expires_at`.

`Identity::required()` returns JSON 401 when APIs need a user.

## Account extras

- Password hash on `accounts`
- Email verification and recovery tokens
- Google OAuth (`account/api/oauth.php`)
- Guest pages redirect via `GuestGuard` when already signed in
- Avatars under `account/assets/`

Public Account APIs: `oauth/google`, `recovery`, `recovery/reset`, `availability`, plus the global login/register exceptions in [API](API.md).

## App gates

- **Dyscover** — empty `publicApi`; unsigned users hitting `/article/…` go to Account login with `?service=dyscover`. Profile rows are `dyscover_users` keyed by `account_id` (`user`, `moderator`; `active` / `suspended` / `banned`).
- **Admin** — HTML and staff APIs require an **active** row in `ielectro_admin.team` for the current account (`Admin\Access`).
- **Www** — pages are public; only tracking/stats APIs are listed as public.

CSRF is required on mutating authenticated APIs. Rate limits apply on login, recovery, and careers apply.
