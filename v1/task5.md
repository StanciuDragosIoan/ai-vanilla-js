Task 5 — Fuzzy Token Matching, Subtopic Scoring, and Indexing

Goal

- Replace brittle substring logic with a tokenized fuzzy-ranking approach for topic and subtopic selection.

Estimated time: 2–4 hours

Learning outcomes

- Build a small token index and implement scoring using exact token overlap and fuzzy token match (edit distance ≤ 1).
- Implement subtopic scoring to prefer specific subtopics (e.g., "powers" vs fallback default).

Implementation steps (no code)

1. Implement a Levenshtein or other small edit-distance helper to compare short tokens.
2. Build a `TOPIC_INDEX` at startup from `FACTS`: for each topic store a set of normalized tokens and for each subtopic store its token set.
3. When processing a fact_lookup:
   - Tokenize query and apply synonyms.
   - For each topic, compute a score: +10 for each exact token match, +4 for each fuzzy token match (levenshtein ≤ 1).
   - Pick the topic with the highest score (score > 0). If no topic scores positive, fallback to a substring check.
4. For subtopic selection: after selecting the topic, compute scores for each subtopic using the same scheme, prefer subtopic if combined score exceeds topic-only baseline.
5. Return structured response indicating topic → subtopic when a subtopic is chosen.
6. Test with edge cases: typos, abbreviations, and mixed-order phrases ("powers in attack titan", "attack titan powers").

Notes and tips

- Use conservative weights (10 and 4) and a simple threshold to avoid noisy matches.
- Keep the index in-memory; it's fast for small `FACTS` sizes.

Next: Task 6 will add tests, logging, and UI polish.
