# Contributing to Another Simple Todoist Sync

Thank you for your interest in contributing to **Another Simple Todoist Sync** for Obsidian!

## Prerequisites

- [Node.js](https://nodejs.org/) (v20 or later recommended) and `npm`
- [Obsidian](https://obsidian.md/) (minimum version `1.13.0`) for manual or end-to-end testing

## Local Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/eudennis/ultimate-todoist-sync-for-obsidian-experiment.git
   cd ultimate-todoist-sync-for-obsidian-experiment
   ```
2. Install dependencies:
   ```bash
   npm install
   ```

## Development & Build Commands

- **Watch mode (development):**
  ```bash
  npm run dev
  ```
- **Production build (without bumping version):**
  ```bash
  npm run build-without-tsc
  ```
- **Local test build (compiles and copies `main.js`, `manifest.json`, and `styles.css` to `LocalBuild/another-simple-todoist-sync/`):**
  ```bash
  npm run build-local
  ```
- **Type-checking:**
  ```bash
  npx tsc -noEmit -skipLibCheck
  npx tsc -p tsconfig.test.json --noEmit
  ```

To test changes in Obsidian, copy `main.js`, `manifest.json`, and `styles.css` into `<your-vault>/.obsidian/plugins/another-simple-todoist-sync/` and reload Obsidian.

## Testing & Linting

- **Unit tests (Vitest):**
  ```bash
  npm test
  npm run test:watch     # watch mode
  npm run test:coverage  # with coverage report
  ```
- **Linting (`eslint-plugin-obsidianmd`):**
  ```bash
  npm run lint
  ```
- **End-to-end tests (optional, local only):**
  The E2E suite in `tests/e2e/` runs real Obsidian against a dedicated throwaway Todoist account. See [tests/e2e/README.md](tests/e2e/README.md) for setup and usage instructions.

## Reporting Issues

- Search [existing issues](https://github.com/eudennis/ultimate-todoist-sync-for-obsidian-experiment/issues) before opening a new one.
- Include your plugin version, Obsidian version, steps to reproduce, and any relevant console output (with **Debug mode** enabled in plugin settings, and verbose logs shown in DevTools).
- Never include your Todoist API token in issue reports.

## Submitting Pull Requests

1. Create a feature or fix branch from `master`.
2. Keep changes focused and well-scoped.
3. Add or update unit tests in `tests/` for parsing, caching, import modal, or API changes.
4. Ensure `npm test`, `npm run lint`, and `npx tsc -noEmit -skipLibCheck` all pass before opening a PR.
5. Open a pull request against `master` with a clear description of what changed and why.
