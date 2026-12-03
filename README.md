# ZISTEA Admin

Internal portal: owner/staff dashboards, reservations, approvals, tables, payments, refunds, customers, notifications, logs and settings. No public site pages.

## Live

- Vercel: https://zisteaadminn.vercel.app/admin/login
- GitHub: https://github.com/YOGESH11K/zisteaadminn

## Local development

Requires Node 22.5+.

```bash
npm install
cp .env.example .env.local
npm run dev      # http://localhost:3001/admin/login
```

Login is password-only. The password is set on the shared API (`ZISTEA_ADMIN_PASSWORD`, default `technavira`). Two wrong attempts lock a client out for one minute.

## Environment variables

| Name | Purpose |
| --- | --- |
| `ZISTEA_API_URL` | Backend base URL (production: `https://zisteaapi.vercel.app`). |
| `ZISTEA_SESSION_SECRET` | Must match the shared API's secret so session cookies verify locally. |
| `NEXT_PUBLIC_SITE_URL` | Customer site URL used in dashboard links. |

Pushes to `main` are connected to the Vercel project `zisteaadminn` and deploy automatically.
