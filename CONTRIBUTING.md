# Contributing to ARA 2964 · Home Guardian · Neighborhood

Thank you for helping keep homes and neighborhoods calmly safe. This project is a local-first, trilingual (EN/PT/ES) static agent: a single `index.html`, no build step, no dependencies, no accounts, no tracking.

## Principles
- **Local-first:** all user data stays in the browser. Never add network calls, analytics, remote fonts or CDNs.
- **Safety without surveillance:** checklists and logs, not monitoring. Never encourage storing alarm codes, key locations or travel dates; never add features that profile neighbors.
- **i18n parity:** every user-facing string exists in English, Português (pt-BR) and Español. A change that adds text in one language must add it in all three, in `index.html`, the READMEs, `docs/guide.md` and `examples/scenarios.md` where relevant.
- **Static and dependency-free:** plain HTML/CSS/JS in `index.html`; tests are plain Node with no packages.

## Development
1. Open `index.html` directly in a browser, or serve the folder with any static server.
2. Make your change, keeping the three languages in parity.
3. Run the test suite:

```sh
node tests/run.mjs
```

CI runs exactly the same command (`node tests/run.mjs`) on every push and pull request; a green local run should mean green CI.

## Documentation
- Update `docs/guide.md` when workflows change, in EN, PT and ES.
- Add or adjust `examples/scenarios.md` when behavior changes, with PT/ES summaries.
- Add a `CHANGELOG.md` entry for user-visible changes.
- Keep README files in sync across `README.md`, `README.pt-BR.md` and `README.es.md`.

## Pull requests
- Small, focused commits with clear messages.
- Describe what changed and how you tested it (`node tests/run.mjs` output).
- No secrets, addresses, routines or personal data in code, docs, examples or screenshots.
