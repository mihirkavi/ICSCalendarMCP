# Agent guide: Calendar Read Plugin

ICS Calendar MCP: a read-only Cloudflare Worker that turns private ICS feeds into free and busy times. See [`README.md`](README.md).

## Commands

- Install: `npm ci`
- Check: `npm run check`, `npm run lint` and `npm test`
- `npm run deploy` publishes the Worker: only when asked.

## Rules

- Public repository: never commit secrets, tokens or personal data.
- Never return event titles or details: only busy and free ranges.
- Keep it read-only with exactly three tools: `list_calendars`, `get_free_busy`, `find_free_slots`. A test enforces this.
- Example feeds and URLs must be synthetic (`calendar.example.com`).

## Folders

- `docs/`: Design notes and verification records.
- `src/`: Worker entry point and error types.
- `tests/`: Vitest tests, run in the Workers runtime without network access.

Each has its own `AGENTS.md`, as do their subfolders.
