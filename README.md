# CYBER VOCAB

A cyberpunk-styled vocabulary hub. One homepage, five neural-linked terminals. Pick a node, jack in, and study.

**Live site:** https://rifat440.github.io/CYBER-VOCAB/

---

## Terminals

| Card | File | Words | Accent |
|---|---|---|---|
| GRE Cyber Vocab | `cyberpunk_gre_vocabulary.html` | 1,111 | Cyan `#05d9e8` |
| Cyber Vocab 400 | `cyberpunk_vocab_400_flashcards_1.html` | 400 | Yellow `#fcee0a` |
| Cyber Vocab 520 | `cyberpunk_vocab_520_flashcards_1.html` | 520 | Pink `#ff2a6d` |
| A-Z Cyber Vocab | `cyberpunk_vocab_az_1925.html` | 1,925 | Purple `#d600ff` |
| Word Smart I (Bangla) | `word_smart_bangla_vocabulary_hub.html` | 833 | Mint `#00ffb3` |

Each card on the homepage uses the accent color of the page it links to.

## Features

- Cyberpunk hub homepage with neon grid background, scanlines and a glitch title
- Five clickable cards linking to the vocab pages, each with a live progress bar read from `localStorage`
- Text-to-speech on every flashcard: tap **LISTEN** or press `S` to hear the word (browser speech synthesis)
- Cut-corner cards with neon glow on hover
- Responsive layout (four columns on wide screens, three on smaller desktops, two on tablets, one on mobile)
- Keyboard focus styles and `prefers-reduced-motion` support
- Pure HTML, CSS and vanilla JavaScript — no build step, no dependencies

## Project structure

```
CYBER-VOCAB/
├── index.html
├── cyberpunk_gre_vocabulary.html
├── cyberpunk_vocab_400_flashcards_1.html
├── cyberpunk_vocab_520_flashcards_1.html
├── cyberpunk_vocab_az_1925.html
├── word_smart_bangla_vocabulary_hub.html
├── brain.png
├── README.md
└── .github/
    └── workflows/
        └── static.yml   ← GitHub Actions deploy workflow
```

All links are relative, so `index.html`, `brain.png` and the five vocab pages must stay in the same folder. The workflow file must live at `.github/workflows/static.yml` for GitHub Pages to pick it up.

## Run locally

1. Clone or download the repository.
2. Open `index.html` in any modern browser.

```bash
git clone https://github.com/rifat440/CYBER-VOCAB.git
cd CYBER-VOCAB
```

## Deploy on GitHub Pages

1. Push all files to the repository root.
2. Go to **Settings → Pages**.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder, then save.
4. The site goes live at https://rifat440.github.io/CYBER-VOCAB/

## Privacy

No accounts, no tracking, no analytics. Revision progress (mastered words) is saved only in your browser's `localStorage`, under the keys `cv_mastered_gre`, `cv_mastered`, `cv_mastered_520`, `cv_mastered_az` and `ujs_ws_mastered`. Clearing your browser data resets your progress.

## Fonts

Orbitron and Rajdhani are loaded from Google Fonts. Without an internet connection the page falls back to system fonts and everything else still works.

## Customize

- **Card colors:** edit the `.c1` to `.c5` lines in the `<style>` block of `index.html`.
- **Card text and links:** edit the five `<a class="card ...">` blocks in `index.html`.

---

*Stay sharp. Stay neon.*
