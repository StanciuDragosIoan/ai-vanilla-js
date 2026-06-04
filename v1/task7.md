Task 7 — Advanced Ranking, Extensibility, and Packaging

Goal

- Add TF-IDF or cosine similarity ranking, a simple plugin/extension hook for new knowledge sources, persistence, and prepare the project for sharing.

Estimated time: 4–8 hours

Learning outcomes

- Understand lightweight information retrieval techniques (TF-IDF, cosine similarity) and when they help over simple token overlap.
- Make the code modular and extensible; package the project for sharing.

Implementation steps (no code)

1. Decide on ranking strategy: TF-IDF + cosine is better for longer topics/documents; token overlap + fuzzy is often sufficient for short keys. Implement TF-IDF only if you have longer paragraphs or many topics.
2. If implementing TF-IDF:
   - Build a document-term matrix for FACTS (treat each topic/default or subtopic as a document).
   - Compute IDF across documents and TF per document; represent documents and queries as TF-IDF vectors.
   - Compute cosine similarity between the query vector and document vectors; rank by similarity.
3. Add an extension API so additional knowledge sources can register:
   - Expose `registerKnowledgeSource({ name, searchFn })` where `searchFn(queryTokens)` can return results.
   - Merge external results with local `FACTS` rankings.
4. Persistence: store `FACTS` updates or user `context` locally using `localStorage` so user name and custom facts survive reloads.
5. Packaging:
   - Add `README.md` with run instructions and explanation of architecture.
   - Consider adding a minimal `package.json` if you plan to add dev tools (linters, formatters) or a dev server.
6. Optional: add a tiny build step to minify assets if you will host this.

Notes and tips

- TF-IDF requires more code but pays off with larger KBs. For small KBs, token/fuzzy matching is simpler and faster.
- Keep plugin API minimal and document expected return shapes.

Congratulations: after completing Task 7 you will have a robust, extensible, and well-documented rule-based conversational agent implemented in vanilla JS.
