Task 2 — Add a Knowledge Base and a Fact Lookup Intent

Goal

- Add a simple in-memory knowledge base (KB) and implement a `fact_lookup` handler that returns stored facts for a matched topic.

Estimated time: 60–90 minutes

Learning outcomes

- Learn KB structure design (keys, default vs subtopics).
- Implement a simple rule-based intent match (keyword/prefix matching).

Implementation steps (no code)

1. In your existing script, create an object named `FACTS` mapping topic strings to either a plain response or an object with a `default` and optional subtopic keys.
2. Define a minimal `INTENTS` array; add an entry for `fact_lookup` with a few regex or substring patterns (e.g., match "tell me about", "what is", "explain").
3. Implement a `detectIntent(text)` function that iterates `INTENTS` and returns the first intent whose pattern matches the text.
4. Implement `handleFactLookup(text)` that:
   - Normalizes the text (lowercase, trim) and strips leading phrases like "tell me about" using simple replace.
   - Searches `FACTS` keys for a substring match. If found, return the `default` string or the corresponding entry.
   - If no exact match, return a fallback message suggesting sample topics.
5. Hook the `processInput()` flow: call `detectIntent`, and if intent is `fact_lookup`, call `handleFactLookup` and render the response.

Notes and tips

- Keep normalization simple at this step. Exact or substring matches will be sufficient to see the behavior.
- Populate `FACTS` with 6–10 varied topics (science, anime, fitness, etc.) to test multiple queries.

Next: Task 3 will add multiple intents (math, name memory, jokes) and tidy the UI (chips & typing indicator).
