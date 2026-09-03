# Architecture

OpenIssue.dev is a Next.js App Router application. The browser calls route handlers that isolate GitHub access, authentication, persistence, recommendations, and email delivery.

```mermaid
flowchart LR
  Browser[React client] <--> Local[(Browser storage)]
  Browser --> Routes[Next.js route handlers]
  Routes --> Search[Search, enrichment, ranking]
  Search <--> GitHub[GitHub APIs]
  Routes --> Auth[Better Auth]
  Auth <--> OAuth[GitHub OAuth]
  Routes --> ORM[Drizzle ORM]
  Auth --> ORM
  ORM <--> Turso[(Turso / libSQL)]
  Cron[Vercel Cron] --> Digest[Digest delivery]
  Digest --> Search
  Digest --> SMTP[Gmail SMTP]
  Digest --> ORM
```

## Main boundaries

- `src/app/`: page, layout, and HTTP routes
- `src/features/issues/components/`: discovery and workflow UI
- `src/features/issues/server/`: GitHub integration, ranking, recommendations, rate limits, and delivery
- `src/features/issues/lib/`: browser/cloud adapters and domain logic
- `src/lib/`: authentication, database client, and Drizzle schema
- `db/migrations/`: ordered database history
- `tests/`: component, domain, server, and route tests

## Persistence model

Guests keep searches locally; signed-in users synchronize them to Turso. Better Auth owns identity and session records. Application tables store user-scoped searches, opportunities, preferences, alert templates, feedback, hidden repositories, and admin membership.

All user-owned queries and mutations are scoped by authenticated user ID. Cascading foreign keys remove dependent records and composite uniqueness prevents duplicate logical records. Contribution history remains live GitHub data; opportunities store only compact issue identity, interaction timestamps, and private workflow metadata.

## Resilience and bounded work

Optional GitHub enrichment degrades independently. Community profiles and responsiveness samples are bounded to 12 candidate repositories and cached for six hours. Search is rate-limited before GitHub access. Delivery timestamps update only after successful email delivery.

See [API reference](API-Reference) and [Security and privacy](Security-and-Privacy).
