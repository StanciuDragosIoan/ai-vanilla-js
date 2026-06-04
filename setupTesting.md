Testing Setup Guide — aiAgentVanillaJs

Overview
This document describes a practical testing strategy for the project: unit tests for pure helpers, integration tests for routing and handlers, and a minimal E2E test for the UI flow. It includes recommended tools, example commands, test structure, and a sample CI configuration.

Test Pyramid

- Unit tests: many, fast, deterministic (helpers: normalize, tokenize, levenshtein). Use Jest + jsdom for browser-like helpers.
- Integration tests: fewer, test combination of modules (detectIntent, processInput, handleFactLookup).
- E2E tests: minimal (1–3), exercised with Playwright or Cypress against a dev server or file URL.

Recommended Tooling

- Node + npm for local test management
- Jest + jsdom for unit/integration tests
- @testing-library/dom (optional) for DOM assertions
- Playwright for E2E automation (or Cypress)

Quick install (run once in project root)

```bash
npm init -y
npm install --save-dev jest jsdom @testing-library/dom
npm install --save-dev playwright
```

package.json scripts (example)

```json
"scripts": {
  "test": "jest",
  "test:watch": "jest --watch",
  "test:integration": "jest tests/integration.test.js",
  "e2e": "playwright test"
}
```

Project test layout (suggested)

- tests/
  - helpers.test.js # unit tests for normalize, tokenize, levenshtein
  - integration.test.js # tests for detectIntent, processInput, handlers
- e2e/
  - fact-lookup.spec.js # Playwright test(s)

Unit test examples to write

- normalize:
  - normalize(' Hello, AoT! ') -> 'hello aot'
  - normalize('A B') -> 'a b'
- tokenize:
  - tokenize('tell me about the speed of light') -> ['speed','light']
- levenshtein:
  - levenshtein('kitten','sitten') -> 1

Integration tests to write

- detectIntent('hi') -> greeting
- processInput('tell me the powers in attack on titan') -> intentName: 'fact_lookup' and response contains expected keyword
- name memory roundtrip: send 'my name is Sam', then 'what is my name' -> returns 'Sam'
- math evaluation: 'calculate 2^10' -> response includes '1024'

E2E test outline (Playwright)

- Start a simple static server (or use `file://` for local HTML)
- Navigate to `v1/index.html`
- Type a test query into the input, press Enter
- Wait for an agent bubble to appear and assert it contains expected text

Run a simple static server (if needed)

```bash
# Quick and simple with npm
npx http-server -c-1 . -p 8080
# or using Python 3
python3 -m http.server 8080
```

Then open `http://localhost:8080/v1/index.html` for E2E tests.

Deterministic tests

- Remove or stub random delays in `sendMessage()` during tests (use a small `TEST_MODE` flag or export helpers so tests call pure functions directly).
- Avoid relying on setTimeout time windows: in integration tests call the handler functions directly.

Local quick harness (optional)

- Add a dev-only `runTests()` function inside `v1/index.html` that runs a small suite of queries through `processInput()` and prints concise pass/fail lines to the console. Use this for rapid manual checks during development.

Continuous Integration (GitHub Actions example)

- Create `.github/workflows/tests.yml` with the following minimal workflow:

```yaml
name: Tests
on: [push, pull_request]
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Setup Node
        uses: actions/setup-node@v4
        with:
          node-version: "18"
      - run: npm ci
      - run: npm test
```

- Keep E2E separate or gated (run only on `main` or nightly to avoid slowing PR feedback).

Test design tips

- Keep helpers pure and export them for testability.
- Assert on keywords or JSON shapes rather than exact HTML markup.
- Use fixtures (`tests/fixtures.json`) for canned queries and expected outputs.
- Add a `DEBUG` flag to enable verbose logging only when needed.

Prioritized plan to add tests now

1. Add `tests/helpers.test.js` (normalize, tokenize, levenshtein). Run `npm test` and fix issues.
2. Add `tests/integration.test.js` for `detectIntent` and `processInput` using direct function calls.
3. Add a single Playwright E2E test for the fact lookup flow (local server required).

If you'd like, I can scaffold the `tests/` files and a minimal `package.json` scripts section now — tell me whether you want Jest tests created, the Playwright test scaffolded, or the quick in-browser `runTests()` harness added to `v1/index.html`.
