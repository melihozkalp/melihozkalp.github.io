# Notes for Claude

- Static personal website served by GitHub Pages from `main` (https://melihozkalp.github.io). No build step.
- `index.html` is bilingual: every visible text has an English `<span class="en">` and a Turkish `<span class="tr">` version. Always update both.
- Style: a plain engineering / scientific report. IBM Plex Sans and IBM Plex Mono, black and white, green only for the "Decision and recommendations" boxes. Numbered sections, tables, numbered figures with captions. No animations, no slogans, no decorative fonts.
- Every project follows: problem, data and method, results, decision and recommendations, limitations.
- Writing: sentence case for headings, plain sentences, correct Turkish punctuation (decimal comma, "%90"), units with a space ("20 %" in English, "%20" in Turkish, "2 °C").
- Images go in `img/` (compressed JPG, max ~1600 px wide). PDFs go in `files/`.
- Never add a phone number or other private contact details. Public contact is email, LinkedIn and GitHub only.
- Version `v1-site` (tag) is the previous design.
