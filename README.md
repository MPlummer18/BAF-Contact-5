# PA Legislator Letter Tool — Vercel Simple Version

This version uses native Vercel API functions instead of an Express catch-all function. It avoids the `functions.api/[...path].js.includeFiles` configuration issue and makes debugging easier.

## Required top-level files/folders

Upload the contents of this folder to GitHub so your repository top level shows:

- `api/`
- `data/`
- `public/`
- `package.json`
- `vercel.json`
- `README.md`

Do not upload only the zip file.

## Test after deploying

Open:

`https://YOUR-VERCEL-APP.vercel.app/api/health`

You should see JSON like:

```json
{ "ok": true, "legislatorCount": 253 }
```

If `/api/health` works, the data file and serverless function are loading.

## Environment variables

In Vercel → Project → Settings → Environment Variables:

```text
LOOKUP_PROVIDER=palegis
GOVERNOR_EMAIL=governor@pa.gov
SMTP_HOST=your_smtp_host
SMTP_PORT=587
SMTP_SECURE=false
SMTP_USER=your_smtp_username
SMTP_PASS=your_smtp_password
MAIL_FROM=Your Organization <no-reply@yourdomain.org>
ORGANIZATION_CC_EMAIL=
```

Email submission will not work until SMTP variables are set.

## Debugging

If the page gives a 500 error, test these URLs:

1. `/api/health` — confirms functions and `data/legislators.json` load.
2. Use Developer test mode with House 87 and Senate 31 — confirms matching works without relying on PA lookup.
3. Submit email only after SMTP is configured.
