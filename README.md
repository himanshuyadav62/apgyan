# Acharya Prashant — Verified Reading Library

Original books Acharya Prashant teaches from or recommends, with a legal copy of each.
**Originals only** — his commentary (Bhāṣya) books are evidence of teaching, not library entries.

## Pages

- **Home / method:** `index.html`
- **Page 1 · Free books:** `free-books.html` — Title | Author | Category | Language | Translator | Free link | Where he mentions it
- **Page 2 · Paid books:** `paid-books.html` — Title | Author | Category | Price (INR) | Official buy link | Where he mentions it
- **Page 3 · Unverified:** `unverified.html` — no confirmed official mention, or no verified legal link ("not found" written honestly)
- **PDF Section:** `pdfs.html` + `pdfs/` — 31 downloaded public-domain book PDFs (scans + Gutenberg typesets), each validated; copyrighted books are links only, never copied

Categories: Upanishads · Gita and Vedanta · Saints' literature · Buddhist and Taoist texts ·
Western philosophy and literature · His own books · Others. **Core** = dedicated official
course/book or monthly live-session scripture. Hindi/English editions preferred.

## Rules honoured

- Mentions only from the official website/app catalogue & courses, official YouTube
  (`@AcharyaPrashant`), official books, and transcribed interviews. Reddit/community
  lists are Page 3, never Page 1/2.
- A free ancient text does **not** make a modern translation free: every Free link is a
  checked public-domain edition (translator + year shown) — Project Gutenberg,
  Wikisource, or Internet Archive / Digital Library of India scans with no lending
  restriction in metadata.
- Duplicates removed; one category at a time, Core first (see progress cards on Home).
- Prices are publisher/retailer list prices found Dec 2026; confirm at the link.
  "not found" = not verified, never invented.

## Deploy (GitHub Pages)

`.github/workflows/pages.yml` deploys the site (HTML + `pdfs/`) to GitHub Pages
on every push to `main` — it goes live automatically once PR #1 merges
(Repo → Settings → Pages → Source: GitHub Actions). Manual redeploy:
Actions → "Deploy to GitHub Pages" → Run workflow.

## Open locally

```bash
python3 -m http.server 8000
# then open http://localhost:8000/
```
