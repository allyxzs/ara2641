# Contributing to ARA 2641 — Meteorologist · Earthquakes

Thank you for improving this local-first, trilingual (EN/PT/ES) earth and climate agent. Code, documentation, translations and weather-informed examples are welcome.

## Ground rules

- **Local-first:** opening `index.html` or GitHub Pages must work with no account, server, tracking or required network calls; user notes stay in the browser until exported.
- **Trilingual parity (i18n):** every visible string must exist in English, Portuguese and Spanish. Update all three languages in the same change and verify language switching.
- **Accuracy:** never imply weather predicts earthquakes. Cite official meteorological and geological services for warnings, label forecasts as forecasts, and state uncertainty plainly.
- **Small changes:** one topic per commit or pull request, with a clear message.

## Tests

```bash
node tests/run.mjs
```

Run before and after your change; CI runs the same command on push and pull requests. The tests check required files, trilingual markers and the Meteorologist/Earthquakes identity.

## Workflow

1. Open `index.html` locally in all three languages.
2. Edit the smallest set of files; keep `docs/guide.md` and `examples/scenarios.md` consistent with the interface.
3. Run `node tests/run.mjs`.
4. Describe the change, its reason, verification and any translation decisions.
