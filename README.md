# BriefReady

"Build a modern website quickly" sounds clear, but it isn't. How many pages? What does "quickly" mean? Who writes the content?

BriefReady catches those gaps before the work starts. Paste a vague client request and it shows what is confirmed, what is unclear and what is still missing. Every point quotes the client's own words, and the tool never guesses.

Try it: https://x-manish94.github.io/BriefReady/

What you can do
- Paste a request and get a draft brief, a deliverables checklist and prioritised questions for the client
- See a clarity score and risk level for the request
- Let AI read the request in context (optional); every quote is checked against your text, and built-in rules take over if AI is unavailable
- Pick a project type (website, app, design, content) or let the tool detect it; each adds its own checks
- Edit anything, including each point's label
- Send the questions to your client with a link; paste their reply code back to move answered points to Confirmed
- Reload any earlier version of the brief
- Copy the brief, or export it as PDF or Markdown
- Your work is saved in your browser; Clear removes it

How to use it
1. Paste a client request (or click Try an example) and click Review request.
2. Check and edit the points, checklist and questions.
3. Click Share with client, send the link, and wait for their reply code.
4. Paste the reply code and click Apply reply.
5. Copy or export the brief.

How it works
```
Browser (index.html)  ->  Cloudflare Worker (worker.js)  ->  Gemini API
   rules, editing,           holds the API key,                returns JSON
   client link, PDF          limits requests
```
- `index.html` is the whole app: HTML, CSS and JavaScript, no build step.
- `worker.js` is a small proxy so the AI key never reaches the browser.
- If the Worker or AI fails, the page uses its own rule-based analysis and says so.
- Work is stored in `localStorage`. The client link carries only the questions (not your original request); the client's reply comes back as a code.

**Privacy:** with AI on, the request text is sent to Google's Gemini API through the Worker. Untick **Use AI** to keep everything in the browser.

Run it yourself
1. `git clone https://github.com/x-manish94/BriefReady.git`
2. Open `index.html` in a browser, or use the VS Code Live Server extension.

That is enough for everything except AI. Without a Worker the AI checkbox is hidden and the rule-based analysis is used.

Turn on AI (optional)
1. Get a Gemini API key from https://aistudio.google.com.
2. In Cloudflare, create a Worker and paste in `worker.js`.
3. Add a Secret named `GEMINI_API_KEY`, and optionally a text variable `MODEL` (for example `gemini-3.5-flash-lite`).
4. In `worker.js`, add your site's address to `ALLOWED`.
5. In `index.html`, set `AI_URL` to your Worker's address.

Files
| File | What it is |
|---|---|
| `index.html` | The app |
| `worker.js` | The AI proxy (Cloudflare Worker) |
| `TESTING.md` | What was tested and the results |

Known limits
- Client replies come back as a code, not live
- Work is saved only in the browser it was made in
- AI quality depends on the model, and the free-tier limit can stop it
- The request limit in the Worker is per server instance, not global
- English works best

Roadmap
1. Live client answers through a small shared store, replacing the reply code
2. Accounts, so briefs sync across devices
3. Paste a chat or email thread; export to Word and Notion
4. More languages and custom templates per team
5. Global rate limiting and a usage dashboard

Built by Team manish5236verma for the TryHackingMe Hackathon.
