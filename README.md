# Competitive Typing

A product and architecture project for ranked, head-to-head typing, with a focus on reproducible scoring and fair matchmaking.

**Status:** M0 · design and workspace scaffold · **Stack:** Planned React · TypeScript · Vite · Fastify · Socket.IO · Supabase

## What it does

- Defines solo practice, 30-second ranked duels, private invitations and clearly labeled recorded opponents.
- Defines server-authoritative time and score, an Elo ranking and a distinction between ranked and unranked play.
- Documents real-time integrity, data minimization and the decisions behind the workspace layout.

## Getting started

Use Node.js 24 and the pnpm version pinned in [`package.json`](./package.json). From the root:

```sh
pnpm install --frozen-lockfile
pnpm check:repo
```

## Project structure

- [`apps/`](./apps/) reserves web and server entry points.
- [`packages/`](./packages/) reserves shared contracts and typing logic.
- [`docs/adr/`](./docs/adr/) records key architecture and product decisions.

## Validation

`pnpm check:repo` checks repository metadata and documentation. Application tests arrive with the runnable foundation.

## Scope and limitations

The browser game and ranked matchmaking are planned. The active milestone is toolchain and application bootstrap.

## Documentation

- [Product rules](./competitive_typing_platform_project.md)
- [Ranking and matchmaking](./docs/RANKING_MATCHMAKING.md)
- [Current status](./docs/STATUS.md)
- [Architecture](./docs/ARCHITECTURE.md)
- [Development](./docs/DEVELOPMENT.md)
- [Market and acquisition research](./GO_TO_MARKET.md)

## License

[MIT License](./LICENSE).
