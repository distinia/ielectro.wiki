# Architecture

iElectro is four Apache vhosts plus a shared framework.

```
Browser
  → www.ielectro.com      public pages, careers, news
  → account.ielectro.com  identity / SSO
  → dyscover.ielectro.com feed, posts, articles
  → admin.ielectro.com    staff tools
        ↓
     Nesh (nesh/src)
        ↓
  MySQL   ·   optional LLM   ·   uploads under each app /assets
```

`nesh/src/autoload.php` registers every `Nesh\App` on each request. The vhost `index.php` then calls `$app->run()`. Segment `0` of the path is `api` or a page name.

**SSO.** A `session_token` cookie is set for `.ielectro.com`. `Nesh\Identity` looks it up in `ielectro_account.account_sessions`.

**Data.** Account, Dyscover, and Admin each own a schema. Www reads Admin over public APIs (`news`, `careers`, `team`, `views`).

**Front controller.** Each app `.htaccess` sends unknown paths to `index.php` and forbids `/database`, `/backup`, and `/storage`.

See [Structure](Structure.md) for folders and [Nesh](Nesh.md) for the request lifecycle.
