# Runway

Runway is a mobile budgeting app for people paid monthly in pounds sterling. It estimates what you can spend today while keeping money aside for essentials until payday.

## First use

Open the app in the browser you plan to keep using. Enter your payday, balance and commitments, then check **Safe today** against the example below. Treat it as an estimate and check upcoming payments before spending.

[Local setup](#run-locally) · [Where your data lives](#data-and-privacy)

## How Safe today works

Runway subtracts bills due before payday, the remaining food budget (the **Food Floor**), scheduled pot top-ups and a buffer from your balance. It divides the remainder by the days until payday. The displayed amount never drops below £0.

For example, if £120 remains after those deductions and payday is 10 days away, Safe today is £12. A red indicator can also mean the food budget is at risk.

## Run locally

With Node.js 22 (used by CI) and npm installed, run these commands from the repository root.

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite. Use fictional amounts for testing and screenshots.

## Data and privacy

The app works offline and stores data in this browser using IndexedDB via Dexie. There is no account or server to restore your data from if you clear site storage. Keep statements, CSVs and personal figures out of the repository.

## Development

- [Budget calculations](src/lib/money.ts) use integer pence. Add tests for changes to rounding, bill dates and protected spending.
- `npm test` runs Vitest. `npm run check` runs lint, tests and the production build.
- Local development defaults to `/`. For deployment under a subdirectory, set `BASE_PATH` at build time to match the hosting path, including the trailing slash.
