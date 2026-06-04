Task 3 — Expand Intents, Handlers, and UI UX

Goal

- Implement more intent handlers (math, remember/recall name, jokes, fallback), add suggestion chips and a typing indicator for better UX.

Estimated time: 1–2 hours

Learning outcomes

- Structure the code into intents + handlers consistently.
- Manage simple conversational context (store/retrieve user name).
- Improve UI responsiveness (typing delay and suggestion chips).

Implementation steps (no code)

1. Expand `INTENTS` with new entries: `math`, `name_memory`, `recall_name`, `joke`, `fallback` (fallback can just be default when detectIntent returns null).
2. Implement `handleMath(text)` to:
   - Remove non-math words and characters, build a safe expression string, evaluate it with a safe approach (avoid eval directly — use `Function()` wrapper carefully) and return the result.
3. Implement `handleNameMemory(text)` to extract names with a regex (e.g., "my name is <name>") and store into `context.userName`.
4. Implement `handleRecallName()` to return `context.userName` if set, or ask the user to provide a name.
5. Implement `handleJoke()` to return a random item from a jokes array.
6. Add UI enhancements:
   - A `addTyping()` / `removeTyping()` pair to show a typing row while the agent composes.
   - A small random delay to simulate thinking and to call `processInput` after the delay.
   - Suggestion chips: a small list per intent and a default set; render them after agent response.
7. Ensure the flow uses `addMessage('user', ...)`, `addTyping()`, then `removeTyping()` and `addMessage('agent', ...)`.

Notes and tips

- Keep handlers small and focused. Avoid mixing UI code into handlers — handlers should return HTML/text only.
- Use `context` as a plain object for small memory slots.

Next: Task 4 will introduce normalization, tokenization, and a synonyms map.
