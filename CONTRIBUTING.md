# Contributing to ARA 2885 — Historian · Genealogy

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history & heritage agent.

## Ground rules
- **Local-first:** the agent must keep working from `index.html` with no account, no server, and no network calls. Never add analytics, trackers, or remote fonts/scripts.
- **Privacy:** genealogy data is sensitive. Do not commit real family data, documents, or photographs of living people; use invented examples only.
- **i18n parity:** every user-visible string must exist in English, Portuguese (pt-BR), and Spanish. A change that adds a label in one language must add it in all three, in `index.html`, the READMEs, `docs/guide.md`, and `examples/scenarios.md` where applicable.
- **Sourcing:** historical claims in docs and examples should show their source type (registry, parish book, census, testimony) and confidence level.

## Development
1. Open `index.html` in a modern browser, or serve the folder statically.
2. Make focused changes; keep the single-file architecture and accessible markup.
3. Run the test suite before committing:

```bash
node tests/run.mjs
```

The tests verify required files, trilingual markers, the banner, and that no external resources are referenced. CI runs the same command on every push and pull request.

## Pull requests
- Describe what changed and why, in English, Portuguese, or Spanish.
- Confirm `node tests/run.mjs` passes locally.
- For translation fixes, note the term you changed and the regional variant you targeted.
- Keep commits small and messages imperative ("Add …", "Fix …", "Document …").

## Reporting issues
Include the browser, the language selected, the steps to reproduce, and — for historical content — the source you believe is correct. Never paste private family records into an issue.
