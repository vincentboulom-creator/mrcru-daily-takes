# Drink Different (MrCru Daily Takes)

A fresh set of wine articles every morning, each with a ready-to-paste LinkedIn post for the MrCru page and a personal repost.

- `index.html` — the page (served by GitHub Pages)
- `fonts/` — the two typefaces, hosted here so the page loads nothing from other sites (both under the SIL Open Font License)
- `data/` — one JSON file per day, plus `index.json` (list of editions) and `seen.json` (URLs already used)
- `voice/voice-guide.md` — how the posts should sound, with real examples
- `sources.md` — publications checked first; edit to add or drop outlets
- `RUNBOOK.md` — what the daily scheduled run does

## What the page does
- Shows each day's edition at https://drinkdifferent.today, pick of the day first.
- Every post can be edited before copying; edits are kept in the reader's browser only.
- A Natural / Punchy / Provocative switch per article, and "Try another opening" on the company post, and "Try another version" on the personal repost (three options each).
- A LinkedIn / X switch on the MrCru post: X shows a short version written to fit 280 characters with the link, and the share button becomes "Post on X".
- "Post on LinkedIn" on the MrCru post opens LinkedIn's composer pre-filled with the text in the box plus the article link (and copies it as a fallback). He switches the author to the MrCru page in the composer.
- Topics on each article and a search across all past editions (`data/archive.json`).

- A small strip under the date: upcoming trade dates (`data/calendar.json`) and an "on this day" line.
- "How were these drafts?" links under each article open a pre-filled email to drinkdifferent69@gmail.com. Review that inbox now and then and fold the feedback into `voice/voice-guide.md`.

The drafts are AI-written starting points. Check the article and the figures before posting.
