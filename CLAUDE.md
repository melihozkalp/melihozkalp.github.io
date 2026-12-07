# Notes for Claude

- Static personal website served by GitHub Pages from `main` (https://melihozkalp.github.io). No build step.
- `index.html` is bilingual: every visible text has an English `<span class="en">` and a Turkish `<span class="tr">` version. Always update both.
- Tags: `v1-site` (first design), `v3-report` (technical-report design). The current design is v4.

## Design (v4, Apple-like minimal)

- Fonts: Inter Tight for headings and big numbers (600–700, tight letter-spacing), Inter for body text. No other fonts.
- Colours: white and light grey bands (`#f5f5f7`), ink `#1d1d1f`, grey `#6e6e73` / `#86868b`. Purple `#6639ba` is the only accent: links, buttons, eyebrow labels, step numbers, the "answer" box (`#f4effc`). Do not add other colours.
- Shapes: rounded cards (22–28 px radius), pill buttons, no shadows except the image lightbox.
- Animations (keep them subtle and keep `prefers-reduced-motion` working): `.rv` reveal on scroll, `.cnt` count-up numbers, sticky figure crossfade (`[data-story]`), drifting isobar lines in the hero, slow zoom on `.zoom` images, top progress bar.

## Writing style (use this as the prompt for any new text)

- Lead with the answer. Each project: eyebrow (project number, type, year), title, one-line question, an "Answer" box with the decision in one or two sentences, then the evidence as numbered steps, then big numbers, then one short limitations line.
- Short, plain sentences. One idea per sentence. Numbers first ("+0.22 °C per decade", not "a warming of about 0.22 degrees was found").
- No slogans, no marketing words (innovative, passionate, cutting-edge, leverage), no exclamation marks.
- Sentence case for every heading. Correct punctuation.
- Units with a space: "2 °C", "1 km". English "90 %", Turkish "%90". Turkish uses the decimal comma ("0,22").
- Turkish text must be natural Turkish, not a word-for-word translation.

## Files and privacy

- Images go in `img/` (compressed JPG, max ~1600 px wide). PDFs go in `files/`.
- Never add a phone number or other private contact details. Public contact is email, LinkedIn and GitHub only.
