# Agent instructions

## Cursor Cloud specific instructions

### Product overview

Coffee Companion (咖啡伴侣) is a **single-file PWA** with no build step, no `package.json`, and no backend. All app logic lives in `coffee_v6.html`. Data is stored in the browser `localStorage`. AI features call the Anthropic API with a user-supplied key stored locally.

### Running locally

From the repo root:

```bash
npx --yes serve . -l 3000
```

Then open `http://127.0.0.1:3000/coffee_v6` (or `/`, which redirects). `serve` is fetched on first use via `npx`; nothing is installed into the repo.

### Lint / test

There is no linter, formatter, or automated test suite in this repository. Verification is manual: serve the static files and exercise the UI in a browser.

### API key behavior

On first visit, the app may prompt for an Anthropic API key. Use **Skip** (guest mode) to exercise non-AI flows: navigation, adding/viewing coffee records, profile, and local persistence. AI features (recommendations, vision, daily insights) require a valid key in **我的** (Profile).

### Service worker

`sw.js` registers in production-like HTTPS contexts. Over plain `http://127.0.0.1`, caching behavior may differ from GitHub Pages; this is expected and does not block local development.

### Deployment reference

Production is GitHub Pages / static hosting (`vercel.json` routes `/` to `coffee_v6.html`). Local dev does not use Vercel CLI.
