Task 1 — Minimal Chat UI and Echo Bot

Goal

- Build a tiny web page that accepts user text and shows a response. Learn the basic DOM flow and event handling.

Estimated time: 30–60 minutes

Learning outcomes

- Understand input capture, event listeners, and simple rendering to the DOM.
- Know where to wire future NLP logic.

Implementation steps (no code)

1. Create a new HTML file with a textarea (or input), a send button, and a chat container element.
2. Add a minimal CSS file to make the layout readable (not required to be fancy).
3. In a script tag, attach an event listener to the send button and to the Enter key on the textarea.
4. When a message is sent, append a new DOM node to the chat container representing the user message.
5. Immediately append a second DOM node for the agent response. For now, have the agent reply with a simple echo like “You said: <message>”.
6. Keep a simple turn counter displayed in the footer to confirm state changes.

Notes and tips

- Keep all logic in a single script for this task. Focus on the flow: input → handler → render.
- Use semantic element names (chat, userInput, sendBtn) so later code can reference them consistently.
- Test in multiple browsers if possible to check event behaviour.

Next: Task 2 will add a tiny knowledge base and basic intent routing.


---

Behavior-first Checklist + Minimal UI Suggestions

Goal
- Implement a functional minimal chat prototype that captures user input, submits it, and displays an agent response (echo). Priority: behavior and clarity, not visual polish.

Estimated time: 30–60 minutes

Learning outcomes
- Understand DOM input capture and event handling.
- Build the main synchronous flow: input → processing → render.
- Create a simple, testable function surface for later unit/integration tests.

Checklist (step-by-step)
1. Project file
   - Create or open `v1/task1.html` (or `index.html`) as the single-file prototype.
2. Minimal markup
   - Add a chat container element (e.g., `<div id="chat"></div>`).
   - Add a single-line or multi-line input (`<input id="userInput">` or `<textarea id="userInput">`) and a send button (`<button id="sendBtn">Send</button>`).
3. Wire input handlers
   - In a script tag, select elements with `document.getElementById` or `querySelector` and store in descriptive variables.
   - Add an event listener for the button click and `Enter` key on the input to call `sendMessage()`.
4. Implement `sendMessage()` (behavior-first)
   - Read `const text = input.value.trim();` and return early if empty.
   - Append a user message node into the chat container (simple `<div class="message user">` with the text).
   - Call a processing function `processInput(text)` that currently returns a string response.
   - Append agent response node into the chat container (e.g., `<div class="message agent">` with response HTML).
   - Clear the input and keep focus on it.
5. Implement `processInput(text)` (minimal)
   - For Task 1 this should be pure and simple: `return 'You said: ' + text;`.
   - Keep `processInput` separate so you can later replace logic with `detectIntent` and handlers.
6. Small UX niceties (optional for Task 1)
   - Show a tiny typing delay: add a `setTimeout` of 200–500ms before appending the agent reply to simulate thinking.
   - Auto-scroll the chat container to bottom after each message.
7. Commit early
   - Make a small Git commit: "task1: minimal chat flow — input, process, echo".

Acceptance tests (manual)
- Type `Hello` and press Send: chat shows user bubble "Hello" and agent bubble "You said: Hello".
- Press Enter in the input to send (no mouse click) and verify same behavior.
- Empty submissions do nothing.

What to avoid copying from the original (for learning)
- Don’t copy complex CSS, avatars, or micro-interactions yet — they add noise.
- Avoid wiring `processInput` directly into UI rendering; keep it return data so tests can call it.

Minimal CSS guidance (keep tiny)
- Use simple classes `.message.user` and `.message.agent` with background colors and padding.
- Keep layout vertical and readable; avoid complex grid/flex layouts at this stage.

Tests to add later (Task 6)
- Unit test `processInput()` returns expected echo for sample inputs.
- Integration test: simulate `sendMessage()` and assert DOM contains both message nodes.

Tips for learning
- Make each change and then run the page — small feedback loops accelerate learning.
- Keep helper functions pure (no DOM) when possible — much easier to test and reason about.
- If you get stuck, push a small WIP commit and ask for a focused review on that piece.

Next step
- When Task 1 is green, move to Task 2: add a tiny `FACTS` map and a basic `detectIntent()` that matches "tell me about" phrases.
