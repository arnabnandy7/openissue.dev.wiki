# Security and privacy

## Data handling

- Public search queries are sent to GitHub APIs.
- Guest saved searches remain in browser storage.
- Signed-in searches, opportunities, private notes, follow-ups, email preferences, feedback, and hidden repositories are stored in Turso.
- Public contribution history is fetched live and is not copied into the database.
- GitHub provider tokens are held in Better Auth account records and used server-side.

## Authorization

Protected routes derive ownership from the session; callers do not select a user ID. User data operations are user-scoped. Administrative email testing additionally checks explicit administrator membership.

The cron endpoint requires an exact `CRON_SECRET` bearer token. Normal runtime database access rejects DDL; privileged schema access is separated and administrator-checked.

## Operator checklist

- Use long, independent random authentication, OAuth proxy, and cron secrets.
- Store secrets in protected deployment variables; never commit `.env.local`.
- Grant GitHub and Turso tokens only necessary permissions and rotate exposed credentials.
- Use a dedicated Gmail App Password.
- Limit OAuth callbacks and trusted origins to expected hosts.
- Apply schema changes through reviewed, ordered migrations.
- Never log authorization headers, tokens, email credentials, or private notes.

Report suspected vulnerabilities privately through the repository owner's security contact or GitHub private vulnerability reporting if enabled. Do not publish exploits or secrets in an issue.

