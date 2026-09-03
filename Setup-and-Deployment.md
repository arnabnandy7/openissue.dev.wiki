# Setup and deployment

## Prerequisites

- Node.js 22 or newer and npm
- A GitHub personal access token
- A Turso database and authentication token
- A GitHub OAuth app
- Gmail SMTP credentials if email delivery is enabled

## Local setup

```bash
git clone https://github.com/arnabnandy7/openissue.dev.git
cd openissue.dev
npm install
cp .env.example .env.local
npm run dev
```

Open `http://localhost:3000`.

## Configuration

| Variable | Purpose |
| --- | --- |
| `GITHUB_TOKEN` | GitHub search and optional metadata enrichment |
| `TURSO_DATABASE_URL` | libSQL database URL |
| `TURSO_AUTH_TOKEN` | Database credential |
| `BETTER_AUTH_SECRET` | Authentication secret of at least 32 random characters |
| `BETTER_AUTH_URL` | Canonical application origin |
| `OAUTH_PROXY_SECRET` | Shared OAuth proxy secret for previews |
| `GITHUB_CLIENT_ID` / `GITHUB_CLIENT_SECRET` | GitHub OAuth credentials |
| `CRON_SECRET` | Bearer token protecting the digest cron route |
| `SMTP_USER` / `SMTP_APP_PASSWORD` | Gmail SMTP credentials |
| `DIGEST_FROM_EMAIL` | Digest sender name and address |

Never commit `.env.local`, credentials, production records, or secrets in logs.

## Database

Apply every file in `db/migrations/` in filename order. Application runtime code is intentionally denied schema-changing statements. Make schema changes with a reviewed migration and update `src/lib/auth-schema.ts` and architecture documentation together.

## GitHub OAuth

Configure these callbacks:

- Production: `https://openissue-dev.vercel.app/api/auth/callback/github`
- Local: `http://localhost:3000/api/auth/callback/github`

Preview deployments authenticate through the stable production OAuth proxy. Keep `OAUTH_PROXY_SECRET` consistent across relevant environments.

## Vercel and email

Add all variables to the appropriate Vercel environments. `vercel.json` calls `/api/cron/weekly-digest` daily at 09:00 UTC. Saved-search recommendations are sent only on Mondays; repository alerts use their selected cadence.

For Gmail, enable two-step verification and create a dedicated App Password. Store it only as a protected environment variable.

## Release checks

```bash
npm run lint
npm test
npm run test:coverage
npm run build
```

After deployment, smoke-test search, OAuth, saved-search restoration, workflow privacy, digest preferences, repository alerts, and an authorized cron request.

