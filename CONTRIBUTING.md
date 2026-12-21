# Contributing to ARA 2800 — Historian · Civilizations

Thank you for helping improve this local-first, trilingual (EN/PT/ES) history and heritage agent.

## Ground rules
- **Local-first:** `index.html` must work offline from the filesystem. No network calls (`fetch`, XHR, WebSocket), no accounts, no tracking, no external assets; user data stays in `localStorage` on the device.
- **i18n parity:** every user-facing string, fact, quiz question, timeline item, and term exists in English, Portuguese, and Spanish with equivalent meaning. Never ship a feature in one language only, and keep `README.md`, `README.pt-BR.md`, and `README.es.md` in sync.
- **Historical accuracy:** as the Historian agent, cite the kind of evidence behind claims (inscription, coinage, chronicle, archaeology), flag contested dates, and never invent quotations or precise figures for poorly documented periods.
- **Accessibility:** keep the viewport meta, semantic landmarks, keyboard focus, and readable contrast on small screens.

## Development
1. Open `index.html` directly in a browser; there is no build step.
2. Edit content and UI in that single file, keeping the data block valid JSON-like structure used by the tests.
3. Run the test suite before every commit:

```sh
node tests/run.mjs
```

It checks the viewport, tool hooks, `localStorage`, EN/PT/ES coverage, absence of network APIs, required files, and the shape of facts, quiz, items, and terms. CI runs the same command on push and pull requests.

## Pull requests
- One focused change per PR, with a clear title and a short description in any of EN/PT/ES.
- If you add a fact, item, or term, add it in all three languages and extend `docs/guide.md` or `examples/scenarios.md` when behavior changes.
- Update `CHANGELOG.md` for user-visible changes.

## Português (resumo)
Mantenha o projeto local-first (sem rede, dados no dispositivo), paridade total EN/PT/ES, precisão histórica com evidências sinalizadas e rode `node tests/run.mjs` antes de enviar.

## Español (resumen)
Mantén el proyecto local-first (sin red, datos en el dispositivo), paridad total EN/PT/ES, precisión histórica con evidencia señalada y ejecuta `node tests/run.mjs` antes de enviar.
