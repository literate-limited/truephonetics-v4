# True Phonetics v4 — Minimal

> Learn every English phoneme. Minimal, fast, offline-ready.

**Live:** [v4.truephonetics.com](https://v4.truephonetics.com)

---

## What It Is

A lightweight phonetics learning app covering all 44 English phonemes (IPA). Text-driven, no video, no framework. Works on slow connections.

### Core Features

- **44 phoneme lessons** — IPA symbol, name, articulation description, example words
- **Audio playback** — Browser speech synthesis (Web Speech API), en-GB voice
- **Record yourself** — Capture your attempt via microphone (MediaRecorder API)
- **Progress tracking** — Mark sounds as mastered, stored in localStorage (no account needed)
- **Offline-ready** — Single HTML file, no CDN dependencies
- **Filter view** — All / Vowels / Diphthongs / Consonants / Mastered / Not Yet

### Phoneme Coverage

| Category | Count |
|----------|-------|
| Monophthong Vowels | 15 |
| Diphthongs | 5 |
| Consonants | 24 |
| **Total** | **44** |

---

## Tech Stack

- **Vanilla HTML/JS/CSS** — zero build tools, zero dependencies
- **Web Speech API** — for audio playback (built into every modern browser)
- **MediaRecorder API** — for recording attempts
- **localStorage** — progress persistence, no database
- Single `index.html` — entire app in one file

---

## Run Locally

```bash
# Option 1: Just open the file
open index.html

# Option 2: Local server (recommended for mic permissions)
npx serve .
# or
python3 -m http.server 3000
```

---

## Deploy to Vercel

```bash
vercel deploy --prod
```

Or connect your GitHub repo to Vercel — it auto-deploys on push.

Configure domain: `v4.truephonetics.com` in Vercel project settings.

---

## Project Structure

```
truephonetics-v4/
├── index.html      # Entire app (HTML + CSS + JS)
├── vercel.json     # Vercel routing config
└── README.md       # This file
```

---

## Design Principles

- **Black + white** — Maximum readability, minimum distraction
- **Text-first** — Every phoneme explained in plain language
- **No login required** — localStorage for progress
- **Works at 2G speeds** — ~35KB total, no external requests
- **Mobile friendly** — Responsive grid

---

## Roadmap (v5+)

- Real native speaker audio files (recorded by phonetics expert)
- Minimal gamification (streaks, sound of the day)
- Phoneme minimal pairs practice
- IPA keyboard for typing practice
- Export progress as PDF certificate

---

## About True Phonetics

True Phonetics teaches phonetic literacy — the ability to accurately connect sound to symbol. Built for language learners, teachers, and anyone who wants to understand how spoken English actually works.

**Website:** [truephonetics.com](https://truephonetics.com)
