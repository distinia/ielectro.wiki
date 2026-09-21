# API

All apps use `Nesh\Api`. Requests look like:

```
METHOD /api/{service}/{method?}/{id?}
```

Examples: `GET /api/posts`, `POST /api/sessions`, `GET /api/user/2`.

## Dispatch

1. `{service}` is a file in `{app}/api/{service}.php` (plural names may fall back to the singular file).
2. The class is `{Folder}\{Service}` (for example `Dyscover\Posts`).
3. Segment 2 is the method (`index` if missing, numeric, or a UUID).
4. A non-null return is JSON `{ success, … }` via `Response::success`.

## Auth

Unless the route is listed on `$app->api->publicApi`:

- **GET** requires a valid session (`Identity::required()`)
- **POST / PUT / PATCH / DELETE** require session **and** CSRF (`X-CSRF-Token` or `csrf_token`)

Always treated as public when matching:

- `POST /api/sessions` (login)
- `POST /api/user` (registration)

Public lists are set per vhost in `index.php`. See each app page for the list.

## CSRF

`Nesh\Security` stores `csrf_token` in a cookie. Frontends send it back on mutating calls.

JSON 4xx/5xx bodies are `{ "success": false, "message": "…" }`.
