# Contributing to ARA 3039 — Fantasy Guide

Thanks for helping the Fantasy Guide lead better creature journeys. This project is deliberately small: one self-contained `index.html`, local-first, trilingual (EN/PT/ES), with no account, server, tracking, or build step.

## Ground rules

- **Local-first stays.** Do not add network calls, analytics, accounts, or external assets. Progress and preferences live in `localStorage` under the `ara3039:` prefix.
- **i18n parity.** Every user-facing string must exist in English, Portuguese, and Spanish with the same meaning. If you add a creature fact, a trail prompt, or a quiz question in one language, add it in all three.
- **Honest limits.** This is guided fantasy, never real travel, safety, or survival guidance, and never diagnosis, therapy, or medical advice. Keep real creature facts labeled as facts and invented encounters labeled as fantasy.
- **Single file.** Keep the app in `index.html`; supporting material belongs in `docs/` and `examples/`.

## Before you commit

Run the test suite exactly as CI does:

```bash
node tests/run.mjs
```

CI (`.github/workflows/ci.yml`) runs the same command on every push and pull request, and GitHub Pages deploys from `main`. If you change behavior, update `CHANGELOG.md`; if you change usage, update `docs/guide.md` and `examples/scenarios.md` in step, keeping the three languages in parity.

## Accessibility and style

Keep semantic HTML, visible focus states, sufficient contrast, and keyboard-operable controls. Prefer plain, warm language over jargon, keep creature greetings consistent across a journey, and always give the traveler a planned return home.
