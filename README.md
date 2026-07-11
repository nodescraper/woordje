<!-- ───────────────────────────  HERO  ─────────────────────────── -->
<div align="center">

<!-- TODO: drop your logo/wordmark here (recommended ~160px tall, transparent PNG or SVG) -->
<img src="docs/screenshots/logo.png" alt="Woordje" height="120" />

# woordje

### Learn vocabulary that actually sticks.

**Woordje** is a spaced-repetition vocabulary trainer for iOS, Android, and the web. Sync words straight from Duolingo, import your existing Anki decks, and practice with an FSRS-powered review engine — the same algorithm Anki itself uses.

<!-- Badges — swap the placeholder links for your real store / CI URLs when ready -->
![Platform](https://img.shields.io/badge/platform-iOS%20%7C%20Android%20%7C%20Web-0EA5E9)
![Built with Expo](https://img.shields.io/badge/built%20with-Expo-000020?logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React%20Native-20232A?logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-FFCA28?logo=firebase&logoColor=black)
![SRS](https://img.shields.io/badge/SRS-FSRS%20v6-8B5CF6)

<!-- TODO: link these to your live listings -->
[**App Store**](#) · [**Google Play**](#) · [**Web app**](#) · [**Chrome extension**](#)

</div>

<!-- TODO: replace with a wide hero banner — e.g. 3 device mockups side by side (2400×1200) -->
<p align="center">
  <img src="docs/screenshots/hero-banner.png" alt="Woordje on phone, tablet, and web" width="100%" />
</p>

> [!NOTE]
> This is a **public showcase repository**. It exists to present the project and its capabilities — the application source code is kept private. Everything below describes the shipping product.

---

## Contents

- [What is Woordje](#what-is-woordje)
- [Screenshots](#screenshots)
- [Features](#features)
- [How it works](#how-it-works)
- [Tech stack](#tech-stack)
- [The Woordje ecosystem](#the-woordje-ecosystem)
- [Roadmap](#roadmap)
- [Design language](#design-language)
- [Privacy &amp; data](#privacy--data)
- [About](#about)

---

## What is Woordje

Most people collect words faster than they can memorize them — a word from a Duolingo lesson here, a phrase from a show there, a stack of Anki cards they never finished. Woordje pulls all of that into one calm, study-first place and schedules exactly what you should review today, so nothing slips through the cracks.

The design goal is a trainer that feels **focused, fast, and encouraging**: one clear action per screen, generous whitespace, immediate feedback, and vocabulary always as the hero.

---

## Screenshots

<!-- TODO: replace each placeholder with a real screenshot (portrait phone shots look best at ~1170×2532 / 3× — or trim to a consistent height). Keep filenames as-is so links don't break. -->

|  Home  |  Practice  |  Statistics  |
|:------:|:----------:|:------------:|
| ![Home screen](docs/screenshots/home.png) | ![Practice session](docs/screenshots/practice.png) | ![Statistics](docs/screenshots/stats.png) |
| Daily greeting, progress ring, and one-tap review | Quiz, flashcard, and type-it exercises | Levels, activity grid, and retention charts |

|  Decks  |  Themes  |  Lock Screen widget  |
|:-------:|:--------:|:--------------------:|
| ![Custom decks](docs/screenshots/decks.png) | ![Themes and accents](docs/screenshots/themes.png) | ![Widget](docs/screenshots/widget.png) |
| Build focused decks with icons &amp; colors | Six accent themes, light &amp; dark | Your next word, one glance away |

<!-- Optional: a short screen-recording GIF reads better than any static shot for the practice flow -->
<!-- ![Practice demo](docs/screenshots/demo.gif) -->

---

## Features

### Capture &amp; import
- **Duolingo sync** — the companion browser extension captures your vocabulary as you learn and syncs it to your account automatically.
- **Anki import** — bring existing `.apkg` decks in with a field-mapping preview, powered by a purpose-built reader (see [ecosystem](#the-woordje-ecosystem)).
- **Manual add** — drop in your own words through the same sync pipeline.

### Practice engine
- **FSRS scheduling** — review timing is driven by [FSRS](https://github.com/open-spaced-repetition) (`ts-fsrs`, Scheduler v6), which models memory with stability, difficulty, and retrievability instead of a single fragile ease factor.
- **Three exercise types** — multiple-choice quiz, flashcard, and type-it, with a mixed mode.
- **Smart sessions** — per-deck daily limits for new and review cards, a learning queue with a learn-ahead timer, and an "Again / Hard / Good / Easy" grading UI.

### Organize
- **Custom decks** — focused spaces for a class, a trip, or whatever you're reading, each with its own daily limits.
- **Mixed view** — practice across everything in one pooled session; each word keeps its own shared SRS state.

### Insight
- **Statistics** — word breakdown (learning / familiar / mastered), estimated level, weekly activity grid, and retention charts.
- **Progress that reads clearly** — status categories instead of raw numbers.

### Make it yours
- **Themes &amp; accents** — six accent colors across full light and dark modes.
- **Lock Screen widgets** — pin your next word to your Lock Screen and choose which deck feeds it.
- **Reminders &amp; haptics** — daily practice notifications and native tap feedback.

### Own your data
- **Export** — download all your words and progress as JSON at any time.
- **Full account controls** — reset progress, delete account, and manage your subscription in-app.

> Widgets, custom decks, Anki import, and themes are part of **Woordje Pro**.

---

## How it works

```
  ┌─────────────┐     ┌──────────────┐     ┌─────────────────┐
  │  Duolingo   │     │  Anki .apkg  │     │  Manual entry   │
  │  extension  │     │   import     │     │                 │
  └──────┬──────┘     └──────┬───────┘     └────────┬────────┘
         │                   │                      │
         └───────────────────┼──────────────────────┘
                             ▼
                    ┌──────────────────┐
                    │  Global word     │   normalized, de-duplicated
                    │  bank (Firestore)│   vocabulary per account
                    └────────┬─────────┘
                             ▼
                    ┌──────────────────┐
                    │  FSRS scheduler  │   decides what's due, when
                    └────────┬─────────┘
                             ▼
              ┌──────────────────────────────┐
              │  Practice  ·  Stats  ·  Sync  │   across iOS · Android · Web
              └──────────────────────────────┘
```

Every capture source converges into a single normalized word bank, the scheduler decides what surfaces today, and your progress stays in sync across every device signed into the same account.

---

## Tech stack

| Layer | Technology |
|---|---|
| Mobile | Expo · React Native · TypeScript |
| Web | React · TypeScript (shared data model) |
| Backend | Firebase Auth · Cloud Firestore · Cloud Functions |
| Scheduling | FSRS via `ts-fsrs` (Scheduler v6) |
| Subscriptions | RevenueCat |
| Capture | Chrome extension (Manifest V3) |
| Design | Custom theme-aware design system (see [`DESIGN_LANGUAGE.md`](DESIGN_LANGUAGE.md)) |

The codebase is organized around small, reusable pieces: UI primitives, word components, practice cards, and stats widgets, with screens handling composition only and services owning all Firestore reads and writes.

---

## The Woordje ecosystem

Woordje is more than one app. Several projects share the same Firebase project and global-word-bank data model:

| Project | What it is | Status |
|---|---|---|
| **woordje-mobile** *(this repo)* | The iOS &amp; Android app | Shipping |
| **woordje web** | Companion web app on the same data model | Shipping |
| **woordje browser extension** | Manifest V3 Chrome extension that captures Duolingo vocabulary and syncs it to your account (email &amp; Google sign-in) | Shipping |
| **Anki reader** | An npm package that parses `.apkg` decks — unzips the archive, reads the embedded SQLite collection, splits `notes.flds` on the `\x1f` unit separator, strips HTML, and normalizes each note into Woordje's import shape. This is what powers the in-app **Anki import** feature. | Published — <!-- TODO: add npm link --> [npm](#) |
| **woordje-conversation** | An AI speaking-practice tool built around Dutch NT2 exam topics. Every word in the conversation is tappable — open a word sheet and add it to your vocabulary. Uses spaCy + wordfreq for token analysis. | In development → [see roadmap](#roadmap) |

> **Cross-reference — the Anki reader:** the import flow deliberately keeps scope minimal. It imports *content* (words + translations) and lets those words enter the FSRS schedule fresh, rather than trying to translate Anki's own scheduler state across versions. Media, cloze deletions, and full `.colpkg` collections are out of scope by design, which is what keeps the reader small, stable, and reusable as a standalone package.

---

## Roadmap

- [x] FSRS scheduling engine (migrated from a hand-rolled SM-2 variant)
- [x] Custom decks with per-deck daily limits
- [x] Anki `.apkg` import via the standalone reader package
- [x] Lock Screen widgets, themes, and accents
- [ ] **woordje-conversation integration** — fold the AI speaking-practice tool into the core product so words you discover mid-conversation flow straight into your word bank and onto the FSRS schedule. This closes the loop: *encounter a word in a real Dutch conversation → tap it → practice it tomorrow.*
- [ ] Per-user FSRS parameter optimization (personalized weights trained from review history)
- [ ] Deeper statistics and retention forecasting

<!-- TODO: reorder / re-check the boxes to match your real status -->

---

## Design language

Woordje follows a documented, theme-aware design system — semantic color tokens, a compact type scale, a small spacing scale, rounded-but-not-bubbly shapes, and subtle depth that prefers borders over heavy shadows. The full reference lives in [`DESIGN_LANGUAGE.md`](DESIGN_LANGUAGE.md).

<!-- TODO: a design-tokens / component-gallery image reads really well here -->
<!-- ![Design system](docs/screenshots/design-system.png) -->

---

## Privacy &amp; data

Woordje is a learning tool, not an ad product. It doesn't sell personal data and doesn't use private vocabulary or learning history for third-party advertising. Passwords are handled by Firebase Authentication, learning data syncs to your account, and you can export or delete everything from within the app. Full details are in the in-app Privacy Policy and Terms.

---

## About

Built and maintained by **[@BalazsCsutar222855](https://github.com/BalazsCsutar222855)**.

Questions, feedback, or press: <!-- TODO: add contact email --> `hello@woordje.app`

<!-- TODO: add links -->
- Website — [#](#)
- App Store — [#](#)
- Google Play — [#](#)

---

<div align="center">

© 2026 Woordje. All rights reserved.

<sub>This showcase repository presents the product; application source is private. Woordje is not affiliated with, endorsed by, or connected to Duolingo, Anki, or Google. Third-party names and marks belong to their respective owners.</sub>

</div>
