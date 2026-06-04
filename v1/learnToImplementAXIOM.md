Skill: learnToImplement — Rebuild AXIOM from Scratch (Prompt + Checklist)

Purpose

- Reusable instruction set to guide rebuilding the AXIOM vanilla-JS agent from scratch. Use this file as a prompt template and checklist when you want to re-run the learning sequence.

How to use

- Open this file and follow the task list sequentially: `task1.md` → `task2.md` → ... → `task7.md`.
- After each task, run the quick tests indicated in `taskN.md` and only advance once the behaviour is correct.

Prompt template (when asking for help from a coach or AI)

- "Help me implement Task N from learnToImplement.md. I have completed tasks 1..(N-1). Show me a step-by-step checklist for Task N, list common pitfalls, and provide 3 test queries I can run to validate correctness. No code—only instructions."

Checklist summary (high-level)

1. Task 1 — Minimal UI and echo: DOM, input capture, append messages.
2. Task 2 — FACTS KB & simple fact lookup: in-memory KB, detectIntent, substring matching.
3. Task 3 — More intents & UX: math, jokes, name memory, typing, chips.
4. Task 4 — Normalization & synonyms: normalize, tokenize, apply synonyms.
5. Task 5 — Fuzzy token matching: Levenshtein, TOPIC_INDEX, token scoring for topic/subtopic.
6. Task 6 — Tests & logging: small test harness, DEBUG logger, accessibility improvements.
7. Task 7 — Advanced ranking & packaging: TF-IDF/cosine (optional), plugin API, persistence, README.

Notes & best practices

- Keep changes small and test after each step.
- Prefer pure functions for NLP helpers (normalize, tokenize, score) so they are easy to test.
- Document any constants or heuristics (weights, thresholds) near the top of the file.
- Use `localStorage` sparingly and provide a way to reset stored state for testing.

Export (for later)

- When you want to re-run the sequence, copy this file and call the prompt template with the target task number. Save test outputs to a `tests/` folder or a browser console log snippet for future debugging.

Good luck — follow the tasks in order and ask for a detailed checklist for any Task N when you need guidance.
