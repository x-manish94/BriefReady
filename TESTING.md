# Testing

BriefReady was tested end to end in a real browser (Chromium, driven by Playwright) and then by hand on the live site.

**Automated result: 36 of 36 tests passed.**

## How the tests were run
- The page was opened in a fresh browser for each group of tests.
- The AI service was replaced by a mock server so that good, broken, slow and missing AI answers could be tested on purpose. The PDF library was served locally so the PDF download could be verified.
- Each test performs the action a user would perform and checks what appears on screen.

## Automated tests
| # | What was checked | Result |
|---|---|---|
| 1 | Empty input shows message, no result | Pass |
| 2 | Whitespace-only input blocked | Pass |
| 3 | 6000-character request handled | Pass |
| 4 | Input capped at 6000 characters | Pass |
| 5 | HTML/script in request is not executed | Pass |
| 6 | Hindi + emoji request does not break | Pass |
| 7 | Several dates and budgets are all captured | Pass |
| 8 | Template detected: Content | Pass |
| 9 | Template detected: App | Pass |
| 10 | Template detected: Design | Pass |
| 11 | Template detected: Website | Pass |
| 12 | Changing a label updates the clarity score | Pass |
| 13 | Refresh keeps the work | Pass |
| 14 | Clear then refresh starts empty | Pass |
| 15 | Corrupted saved data does not break the page | Pass |
| 16 | Copy with empty brief gives a message | Pass |
| 17 | Export PDF downloads a real PDF | Pass |
| 18 | Download .md works | Pass |
| 19 | Share creates a link without the original request | Pass |
| 20 | Client page shows only the questions | Pass |
| 21 | Client cannot create an empty reply code | Pass |
| 22 | Invalid reply code is rejected politely | Pass |
| 23 | Valid reply moves points to Confirmed and updates the brief | Pass |
| 24 | Same reply applied twice is blocked | Pass |
| 25 | Version history records the steps | Pass |
| 26 | Broken client link shows a clear message | Pass |
| 27 | No script errors in the main journey | Pass |
| 28 | AI mode good: uses AI | Pass |
| 29 | AI: fabricated quote is removed | Pass |
| 30 | AI result is topped up with rule-based missing checks | Pass |
| 31 | AI deadline question is not duplicated by a rule check | Pass |
| 32 | AI mode 500: falls back to rules, site still works | Pass |
| 33 | AI mode badjson: falls back to rules, site still works | Pass |
| 34 | AI mode abort: falls back to rules, site still works | Pass |
| 35 | Repeated clicks send only one AI request | Pass |
| 36 | Client reply resolves an AI-found unclear point | Pass |

## Manual checks on the live site
These were done by the team on https://x-manish94.github.io/BriefReady/ with the real AI service:
- A request is analysed by the real AI and the page says "Analysed by AI".
- The client link, the client's answers, the reply code and Apply reply work from start to finish.
- Export PDF downloads a readable brief.
- Refreshing the page keeps the work.

## Bugs found and fixed during testing
- Applying the same reply code twice created duplicate points. It is now blocked with a clear message.
- Only the first date or budget in a request was found. All of them are found now.
- AI quotes were sometimes whole sentences. The AI is now asked for the shortest phrase.
- Copy, PDF and Markdown buttons did nothing useful with an empty brief. They now say so.

## Not covered
- Real AI answers are not tested automatically, because they change from run to run. Every AI answer is checked in the page instead: quotes must exist in the original text.
- Mobile layout was checked visually, not with an automated test.
