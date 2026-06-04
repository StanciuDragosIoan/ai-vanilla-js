Task 4 — Normalization, Tokenization, and Synonyms

Goal

- Make matching more robust by normalizing input, tokenizing queries, and applying a small synonyms map for common abbreviations.

Estimated time: 1–2 hours

Learning outcomes

- Know how to preprocess natural language for rule-based systems.
- Learn how synonyms improve recall for short forms and aliases.

Implementation steps (no code)

1. Add a `normalize(text)` function that lowercases, strips punctuation, collapses whitespace.
2. Add a `tokenize(text)` function that splits normalized text into tokens and filters out stopwords (a short stopword list is enough).
3. Create a `SYNONYMS` mapping for common aliases (e.g., `aot` → `attack on titan`, `op` → `one piece`, `dbz` → `dragon ball`).
4. Add `applySynonyms(tokens)` that maps tokens to canonical forms using `SYNONYMS`.
5. Update `handleFactLookup` to use the tokenized form:
   - Tokenize the user query, apply synonyms.
   - For now, still prefer a substring match on topics as a quick path, but also compute token overlap counts and use them as a tiebreaker.
6. Test with variants: "Tell me about AOT powers", "AoT characters", "op characters".

Notes and tips

- Keep `SYNONYMS` small but extendable. Store it near the top of the file so it’s easy to edit.
- Tokenization and synonyms should be applied consistently to both user query and topic/subtopic keys.

Next: Task 5 will replace substring matching with full tokenized fuzzy scoring (Levenshtein) and subtopic scoring.
