# Troubleshooting

## Search fails or is partial

- Confirm `GITHUB_TOKEN` is valid. Search can work while optional enrichment is incomplete.
- `429` means the one-minute search throttle was reached; wait, then retry.
- `502` usually indicates an upstream GitHub failure. Inspect sanitized server logs.
- **Unknown** can be expected when a bounded sample lacks enough data.

## GitHub sign-in does not return

- Ensure `BETTER_AUTH_URL` matches the origin.
- Ensure the OAuth callback ends in `/api/auth/callback/github`.
- Check the GitHub client credentials and `BETTER_AUTH_SECRET`.
- For previews, check the production OAuth proxy and matching `OAUTH_PROXY_SECRET`.

## Searches do not synchronize

- Guest searches are intentionally local.
- Confirm sign-in and Turso credentials.
- Apply every migration in filename order.
- Cloud failure should not erase local searches; retry after connectivity returns.

## Digests do not arrive

- Confirm SMTP variables and a valid Gmail App Password.
- Confirm the user enabled the digest and has searches or a repository template.
- Weekly search delivery occurs Monday; repository alerts follow their cadence.
- Manual sends start the same six-day cooldown.
- Unchanged repository-only alerts are intentionally skipped.
- Verify the cron bearer token matches `CRON_SECRET`.

## Build or database errors

- Use Node.js 22+ and run `npm install` in the application repository.
- Ensure all migrations and `src/lib/auth-schema.ts` agree.
- Do not run DDL through the normal runtime database client.
- Run lint, tests, and build separately to isolate the failing stage.

When opening an issue, include reproduction steps, expected and actual behavior, sanitized logs, runtime versions, and the failing command. Never include secrets.

