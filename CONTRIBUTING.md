# Contributing to ARA 2736 — Field Biologist · River Fish

Thank you for improving this local-first, trilingual (EN/PT/ES) field-biology agent for river fish.

## Principles
- **Local-first:** no accounts, tracking, or network calls for core features; survey data stays on the device unless explicitly exported.
- **Trilingual parity:** every user-facing string and document section exists in English, Portuguese (pt-BR), and Spanish with equal meaning.
- **Scientific rigour:** preserve effort, units, zero catches, confidence levels, and raw notes; never encourage unpermitted handling or sampling.

## Development
1. Open `index.html` directly in a browser; there is no build step.
2. Keep the page usable offline and usable with gloves, glare, and one hand in the field.
3. Run the tests before committing:

```bash
node tests/run.mjs
```

All tests must pass. If file layout changes, update `tests/run.mjs` and CI together.

## i18n parity checklist
- [ ] EN/PT/ES strings updated together
- [ ] README.md, README.pt-BR.md, README.es.md in sync
- [ ] docs/guide.md updated in all three languages
- [ ] Species and measurement terms checked in each language

## Commits and pull requests
Use clear imperative messages, explain the biological rationale, and report the `node tests/run.mjs` result. Small single-purpose PRs are reviewed fastest.

## Reporting issues
Include browser, language, survey method, steps to reproduce, and expected versus actual behaviour. Never post exact locations of vulnerable species publicly.
