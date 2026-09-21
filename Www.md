# Www

Public company site at [www.ielectro.com](https://www.ielectro.com). Folder: `www/`. No dedicated database.

## Purpose

Marketing pages: home, services, team, careers, news. Careers applications and news content are stored in **Admin**.

## Structure

- `pages/` — `home`, `services`, `team`, `careers`, `news`
- `scripts/core/` — navbar, footer, consent banner, page-view tracking
- `api/` — `views` (`views/track`), `stats`

Root `index.php` at the repo only redirects to `/www` if that docroot is used.

## Platform

`publicApi`: `views/track`, `stats`. HTML is public. Navbar/footer load news-related data from Admin public APIs (`news`, `careers`, `team`).

Page views are posted to `/api/views/track` and stored in Admin (`www-page-views` SQL).

Nesh injects head tags; www JS wraps each page with nav and footer. Mobile nav and the essential-cookie bar are www-only.
