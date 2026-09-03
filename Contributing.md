# Contributing

Create a focused branch from the latest default branch. Common forms are `feature/descriptiveFeatureName`, `bugfix/descriptiveBugName`, and `fix/descriptiveFixName`.

Keep logic near its existing feature boundary and avoid unrelated refactors. Update tests and documentation with behavior changes.

## Required checks

```bash
npm run lint
npm test
npm run test:coverage
npm run build
```

Test validation, authorization, transformations, error handling, and user behavior. Keep Vitest and SonarQube coverage exclusions aligned.

## Database changes

A schema change needs an ordered SQL migration, matching Drizzle schema update, constraint and behavior tests, and architecture/setup documentation updates. Never include credentials or production data.

## Pull requests

Explain what changed and why, list database or operational impact, include verification results, and link the issue with `Closes #<number>` when appropriate.

```bash
git commit -s -S -m "type: concise description"
```

See [Setup and deployment](Setup-and-Deployment) and [Architecture](Architecture).

