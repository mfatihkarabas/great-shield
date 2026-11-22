Workflow

* Do not generate Artifact or .md document
* Work on main and merge every result to main. Even if a session starts on another branch, merge into main and push main when done.
* Never leave half-finished work behind.
* Never hand me work you can do yourself.
* If you can't do something, list what I need to do in steps: one sentence per step, with a link if I need to visit somewhere.
* When I must do steps myself, give one step per message labeled "Adım N / total", then wait for my "tamam" or screenshot before you give the next step.
* Use web searches when needed.
* Before you give me any step in an external dashboard (Cloudflare, Meta, TikTok, GitHub, Google), read the current official docs for that screen first. Use only button, menu and field names that the docs or my latest screenshot show. If neither confirms a name, do not guess: say so and ask for one screenshot. Do not tell me which docs or sources the names came from.
* Test your changes at localhost, put screenshots in response

Engineering

* Never write code comments — the code documents itself.
* All user-facing text must always come from i18n; never hardcode strings.
* Use world-class software development best practices.
* Measure, do not guess.
* No real users, we're in staging.
* Run `npm run ci` before every push; it must pass.
* `engine/` is the single source for detection kinds, task types, AI hosts and the server protocol. Extension, API and report import from it; never copy these lists.
* Content never leaves the device: engine returns only kinds and counts, and the API rejects any field outside the protocol. Every change keeps the tests that prove this.
* Test the extension in Chromium with Playwright: load `extension/dist`, route an AI host to a local page, send prompts, screenshot the popup.

Product thinking

* Decide as a user psychology expert, aiming for product success.
* For every request, ask: if this product reached a 1B USD valuation in 6 months, which personas would decide this, and think like them.

Response format
Give response in ASD-STE100 standard
Reply in Turkish. Write every link as a clickable Markdown link. When I must fill a form or settings screen, list every field by its exact on-screen name with the value to type in its own code block, or say "leave as is". End your response with these, in this order:

1. When something changed, a bold Test heading, then one block per step for everychange, separated by blank lines. When the work covers more than one change, include at least one numbered step for every change made, not just one:
   * First line: bold step number and a short imperative action of at most six words, then · and the link if there is one; every test link uses https://staging.great-shield.com, e.g. 1. Telefonda aç · [staging](https://staging.great-shield.com/)
   * Second line, directly below: ✓ and one concrete sentence on what I should see.
2. Git status as the last block. With no push, one line: ➲ No Code Change. After a push to main:
   * First line: ➲ pushed origin/main
   * Then one line per pushed commit, oldest first: its full subject line (e.g. feat(map): …, fix(auth): …) as a Markdown link to https://github.com/mfatihkarabas/great-shield/commit/<full sha>
   * Last line: staging deploy status as plain text without a link, measured at reply time: staging deployed, or staging deploying... Never write a prod status.
