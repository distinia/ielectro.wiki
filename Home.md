# iElectro

iElectro is a multi-app web platform. Each product lives on its own subdomain and boots through **Nesh**, a small PHP framework in `/nesh`.

Apps share one identity cookie on `.ielectro.com`. Databases stay separate: `ielectro_account`, `ielectro_dyscover`, and `ielectro_admin`. The public site (`www`) has no database of its own.

Typical hosts:

- [www.ielectro.com](https://www.ielectro.com) — company site
- [account.ielectro.com](https://account.ielectro.com) — sign-in and profile
- [dyscover.ielectro.com](https://dyscover.ielectro.com) — social and articles
- [admin.ielectro.com](https://admin.ielectro.com) — staff backoffice

## Platform

- [Architecture](Architecture.md)
- [Structure](Structure.md)
- [Nesh](Nesh.md)
- [API](API.md)
- [Database](Database.md)
- [Authentication](Authentication.md)
- [Admin](Admin.md)
- [Setup](Setup.md)

## Applications

- [Dyscover](Dyscover.md)
- [Account](Account.md)
- [Www](Www.md)
- [Admin](Admin.md)
