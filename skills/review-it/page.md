# The page

How you turn the proved findings into `review.json`, a page the user reads in two minutes and can act on. Explain it as you would to a bright child with ADHD: clever, new to this code, and gone the moment a sentence runs long, wanders or asks them to hold something in mind.

## A slideshow that tells a story

The page is a slideshow, one bite per slide, because a wall of text loses the reader (a 1,161-word page was "wayyy too wordy"; the user asked for "bite sized pieces", "a slideshow" with "analogies" that "tells a story", assuming they have no context). `tour.py review` builds it from these fields:

- **`story`**: two to four slides that set the scene for a reader who has never seen the PR, each `{kicker, title, says, analogy, example, items, link}`.
  1. The setting: who uses this and what they do today, in the words its users use.
  2. The new idea the PR adds, with an everyday analogy and a round-number example.
  3. On a re-review, where things stand: the reviewer's earlier points as at most five `items`, each starting ✅, 🟡 or ❓.
- **`findings`**, most serious first, one slide each: `what` (at most 12 words, the slide title), `why` (two short sentences), `analogy` (one everyday comparison), `example` (at most 12 words, real numbers), `fix` (at most 6 words, no code), `stake` (at most 8 words), `at` (`path:line`, shown as a code link), `link` (an admin record, shown as Real example), `lenses`, `status` (`ran` or `walked`), `tier`.
- **`questions`** with `questionsTitle`: one slide, at most five, each a single sentence.
- **`verdict`**: the last slide, `{title, says}`. Approve or not, and why, in two sentences.
- **`clean`** and **`dropped`** fold away under the verdict, each at most 10 words. `score` goes there too.

Show the evidence on the slide so the reader never has to click (Tim, 31 Dec 2026: "instead of relying on the links i want you to add them into here as visuals so i dont even need to click"):

- Every finding's `at` shows that line of code with two lines either side, so point `at` at the line that causes the problem.
- Any slide takes a `visual`, or a list of them. Draw the real record's data, not a description of it.
  1. `bars`: compare amounts, `{kind, title, bars: [{label, amount, tone, value}], limit: {amount, label}}`. Use it for "pays now against offered", or "owed against the limit".
  2. `timeline`: dated amounts, `{kind, title, points: [{label, amount, tone}], legend: [{label, tone}]}`. Tone `out` hatches what the code leaves out.
  3. `mock`: what staff see on screen, `{kind, title, rows: [{text, tone, note}]}`. Tone `bad` outlines the row that's wrong, and `label` is a heading.
  4. `flow`: steps in order, with the same `rows` as `mock`.
- Tones are `plain`, `good`, `warn`, `bad` and `out`. Links stay as small buttons under the picture.

Let the reader ask. `../walk-me/ask.py <pages-dir> <repo-checkout> [port]` serves the slides with a question box under each one, and answers with the same pictures plus the line of code. Build the page with its address as the last argument, `tour.py review <n> review.json out.html <address>/<page>`, so a copy shown elsewhere links each slide to its question box. Share the port only behind a sign-in.

A slide's `says` is at most 36 words, in sentences of at most 12. `tour.py` warns when a slide runs over; fix every warning before saving.

## Words

- Write for a bright child with ADHD. The first line of every part says the point. Sentences of at most 12 words, one idea each; if a sentence needs a comma, try two.
- Anything with an order is a numbered list, and no list runs past five items.
- Every idea gets a concrete, everyday example with round numbers, and every finding ends with what to do.
- No tangents, history or caveats in the main text; they go under "more" or nowhere.
- Business words first, then the entity or field in brackets the first time it appears: "each order's ship date (`Order.shipDate`)", "the stock arrival (`StockArrival`)". The reader is learning the code, so the names are the bridge to it; never leave a name unexplained, and never use jargon for an idea that has no name in the code ("the payments wait their turn", not "row-level lock contention").
- Merge the same problem raised by both reviewers into one finding, keep the more serious tier, and name both.
- Never add a claim the findings do not carry, and never soften one the numbers proved.
- The reviewers worked to an expert standard and name their methods; the page keeps their rigour and drops their jargon. A low-confidence finding says so in plain words ("not sure yet: needs a check of …").
