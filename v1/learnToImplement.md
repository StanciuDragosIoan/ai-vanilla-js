Skill: learnToImplement — Reusable Implementation Guide (Generic)

Purpose

- A project-agnostic checklist and prompt template to guide iterative implementation and learning across small software projects. Use this to decompose work into concrete learning tasks and to request focused help.

How to use

- Copy this file into any new project and adapt the task details (filenames, entry points) to your repo.
- Complete tasks sequentially; each task builds on the previous one and increases project complexity.
- After each task, run the suggested checks and only move to the next task once behaviour is correct and understood.

Prompt template (for coach or AI help)

- "I'm implementing Task N from my project plan. I have completed tasks 1..(N-1). Provide a concise, step-by-step checklist for Task N, include common pitfalls, and give 3 concrete tests I can run to validate correctness. No code—only instructions."

Generic Task Sequence

1. Task 1 — Minimal Entry Flow
   - Goal: create the simplest runnable entry point (web page, CLI, or small app) that accepts input and displays output.
   - Deliverables: input capture, submit handler, and an immediate echo response.

2. Task 2 — Core Data Model & Routing
   - Goal: introduce a simple in-memory data model and a routing function to select handlers based on rules.
   - Deliverables: a data structure (map/object), `detectRoute(input)` (keyword/prefix matching), and `handleRoute()` returning model content.

3. Task 3 — Handlers & Minimal Context
   - Goal: add multiple handlers with distinct responsibilities and a lightweight session context/store.
   - Deliverables: handlers for at least two different behaviours, `context` object persisted for session, and simulated processing delay/indicator.

4. Task 4 — Normalization & Tokenization
   - Goal: make matching robust to punctuation, casing, and stopwords.
   - Deliverables: `normalize(text)`, `tokenize(text)`, and an optional `SYNONYMS` map to canonicalize common aliases.

5. Task 5 — Fuzzy Matching & Ranking
   - Goal: move from brittle substring checks to token overlap + fuzzy matching (edit distance) with scoring for better recall.
   - Deliverables: token index built at startup, scoring function (weights, thresholds), and sub-item ranking logic.

6. Task 6 — Tests, Logging & Accessibility
   - Goal: add a lightweight test harness, unobtrusive logging, and basic accessibility improvements.
   - Deliverables: `runTests()` harness, `DEBUG` toggle for logger, ARIA attributes or accessible markup, and unit-like checks for core helpers.

7. Task 7 — Extensibility & Packaging
   - Goal: make the project modular and extensible; add persistence and documentation for sharing.
   - Deliverables: plugin/extension API, optional advanced ranking (TF-IDF/cosine) for larger data, `localStorage` persistence for minimal state, `README.md`, and packaging notes.

Common Pitfalls

- Changing many things at once — prefer small, testable increments.
- Mixing UI and core logic — keep core handlers pure and UI-specific code separate.
- Over-relying on fragile regexes — prefer tokenization and small synonym maps for maintainability.

Testing Checklist (examples to adapt)

- Unit tests for helpers: `normalize('Hello!') -> 'hello'`; `tokenize('Tell me about X') -> ['x']`.
- Integration tests: run a set of representative inputs through the main `process(input)` function and assert expected handler names or response snippets.
- UX tests: verify input → processing delay → output flow visually and ensure keyboard accessibility (Enter key, focusable buttons).

Best Practices

- Keep helper functions pure and isolated for easy unit testing.
- Document heuristics (weights, thresholds) near the top of main modules.
- Use feature flags (`DEBUG`, `USE_FUZZY`) to toggle behaviours during development.

Export / Reuse

- Copy this file into new projects and adapt the task details. Use the prompt template above when requesting targeted help for a specific task.
- Optionally maintain a `tests/` folder or notebook of passing test cases for regression checks.

If you want, I can now generate a single `README.md` that sequences these tasks for this repository or expand any Task N into a detailed checklist with concrete test cases.
