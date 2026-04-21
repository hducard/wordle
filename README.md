# Wordle — Technical Documentation

---

## Table of Contents

1. [Overview & Technology Stack](#1-overview--technology-stack)
2. [Architecture](#2-architecture)
3. [Design System & UI](#3-design-system--ui)
4. [Game Logic & Algorithms](#4-game-logic--algorithms)
5. [Production Readiness — Open Questions & Future Work](#5-production-readiness--open-questions--future-work)

---

## 1. Overview & Technology Stack

### What It Is

This is a browser-based clone of the NYT Wordle game. Players have six attempts to guess a hidden five-letter word. After each guess, each tile flips to reveal colour-coded feedback: **green** for a correct letter in the correct position, **yellow** for a correct letter in the wrong position, and **grey** for a letter not present in the answer. The game selects a new word each calendar day, consistent for all players on the same date.

### Technology Stack

| Layer | Technology | Version / Notes |
|---|---|---|
| Markup | HTML5 | Semantic, single-page document |
| Styles | CSS3 | Vanilla — no preprocessor or framework |
| Logic | JavaScript (ES6+) | Vanilla — no runtime dependencies |
| Runtime | Browser | Any modern browser (Chrome, Firefox, Safari, Edge) |
| Build tooling | None | Zero-dependency, zero-build-step |
| Package manager | None | Single `.html` file, fully self-contained |

### Why No Framework?

The deliberate choice to avoid React, Vue, Angular, or any other framework is motivated by the scale of the problem. Wordle's UI state is a 6×5 grid of tiles and a keyboard — approximately 38 DOM nodes total. At this scale, the overhead of a virtual DOM, a module bundler, a hydration step, and a build pipeline would exceed the complexity of the application itself. Vanilla HTML/CSS/JS loads instantly, needs no `npm install`, has no dependency vulnerabilities, and runs in any browser tab directly from the filesystem.

The same reasoning applies to CSS: there is no Tailwind, no CSS Modules, no styled-components. The stylesheet is ~200 lines and every rule is purposeful.

---

## 2. Architecture

### File Structure

```
wordle/
├── index.html      # Entire application — markup, styles, and logic in one file
└── README.md       # This document
```

The application is intentionally a single-file monolith. This is appropriate for its scope: no server, no build step, no deployment pipeline. The three concerns (structure, presentation, behaviour) are co-located because they are tightly coupled and the file is small enough that separation would add friction without adding clarity.

### High-Level Architecture Diagram

```
┌──────────────────────────────────────────────────┐
│                   Browser Tab                    │
│                                                  │
│  ┌─────────────┐   ┌──────────────────────────┐  │
│  │   HTML DOM  │◄──│     JavaScript Engine    │  │
│  │             │   │                          │  │
│  │  - header   │   │  State (module-level)    │  │
│  │  - message  │   │  ┌─────────────────────┐ │  │
│  │  - board    │   │  │ answer: string       │ │  │
│  │  - keyboard │   │  │ currentRow: number   │ │  │
│  │  - modal    │   │  │ currentCol: number   │ │  │
│  └──────┬──────┘   │  │ currentGuess: char[] │ │  │
│         │          │  │ gameOver: boolean    │ │  │
│         │ DOM      │  │ tiles: Element[][]   │ │  │
│         │ mutations│  └─────────────────────┘ │  │
│         └──────────│                          │  │
│                    │  Event Sources           │  │
│                    │  ┌──────────┐ ┌────────┐ │  │
│                    │  │ keyboard │ │  keydn │ │  │
│                    │  │  clicks  │ │ events │ │  │
│                    │  └────┬─────┘ └───┬────┘ │  │
│                    │       └─────┬─────┘      │  │
│                    │        handleKey()        │  │
│                    └──────────────────────────┘  │
└──────────────────────────────────────────────────┘
```

### State Management

There is no state management library. State lives in six module-level variables:

| Variable | Type | Purpose |
|---|---|---|
| `answer` | `string` | The target word for the current game |
| `currentRow` | `number` | Which row (0–5) the player is on |
| `currentCol` | `number` | Which column (0–4) is the next empty tile |
| `currentGuess` | `char[]` | Letters typed in the current row |
| `gameOver` | `boolean` | Guard flag — blocks input after win or loss |
| `tiles` | `Element[][]` | 2D reference to all tile DOM nodes |

State mutations happen exclusively inside dedicated functions (`addLetter`, `deleteLetter`, `submitGuess`, `initGame`). There is no two-way binding and no reactivity system — each function reads state, mutates it, then manually updates the DOM to reflect the new state. This is explicit, traceable, and straightforward to debug.

### Input Pipeline

```
Physical keyboard ──┐
                    ├──► handleKey(key) ──► addLetter / deleteLetter / submitGuess
On-screen key click ┘
```

Both input sources funnel into a single `handleKey(key: string)` function, which normalises the key value (e.g. `'Backspace'` → same path as `'⌫'`) and dispatches to the appropriate handler. This keeps input logic in one place and means there is no divergence between physical and virtual keyboard behaviour.

### Word Selection

```js
const dayIndex = Math.floor(Date.now() / 86400000) % WORD_LIST.length;
```

The answer is derived deterministically from the current UTC date divided by the number of milliseconds in a day. No server call is needed. The same date produces the same index for every user, creating a shared daily puzzle without a backend.

---

## 3. Design System & UI

### Colour Palette

The app uses the same dark-mode palette as the original NYT Wordle.

| Token | Hex | Usage |
|---|---|---|
| Background | `#121213` | Page background |
| Surface | `#1a1a1b` | Modal card background |
| Border (empty) | `#3a3a3c` | Unfilled tile border, absent key bg |
| Border (typed) | `#565758` | Tile border once a letter is entered |
| Key default | `#818384` | Untried keyboard key background |
| Correct | `#538d4e` | Green — right letter, right position |
| Present | `#b59f3b` | Yellow/gold — right letter, wrong position |
| Absent | `#3a3a3c` | Dark grey — letter not in word |
| Win accent | `#e74c3c` | Red — answer reveal on loss |

### Layout

The layout is a vertical flex column with three zones:

```
┌──────────────────────┐
│        Header        │  Fixed height, centred title
├──────────────────────┤
│   Toast Message      │  36px reserved space, always present to prevent layout shift
├──────────────────────┤
│                      │
│    Game Board        │  flex-grow: 1, fills available vertical space
│    (350×420px)       │
│                      │
├──────────────────────┤
│    On-screen KB      │  Fixed at bottom, max-width 500px
└──────────────────────┘
```

The board is a CSS Grid: `grid-template-rows: repeat(6, 1fr)` with each row being a nested five-column grid. Tile sizing is implicit from the fixed `350×420px` board container divided equally by gap and grid fractions.

### Typography

The font stack `'Clear Sans', 'Helvetica Neue', Arial, sans-serif` matches the NYT original. Clear Sans is not loaded from an external CDN — the browser falls back gracefully to Helvetica Neue or Arial. All game text is `uppercase` via CSS `text-transform` so the source strings can remain lowercase.

### Animation System

Five CSS animations drive all feedback:

| Name | Trigger | Duration | Description |
|---|---|---|---|
| `pop` | Letter typed into tile | 100ms | Tile briefly scales up to 112% then back |
| `flip` | Row submitted | 500ms per tile, staggered 300ms | Tile rotates on X-axis; colour class applied at 50% (mid-flip) so the colour is hidden until the tile faces away then returns coloured |
| `shake` | Invalid guess | 500ms | Row oscillates horizontally to signal error |
| `bounce` | Win | 800ms per tile, staggered 100ms | Winning row tiles bounce upward in sequence |

The staggered flip uses `setTimeout(i * 300ms)` per tile, so the five tiles in a row reveal left-to-right over 1.5 seconds total. The colour class is added at the 250ms mark inside each 500ms flip cycle — timed to coincide with the tile being edge-on and invisible, producing the illusion of the tile flipping to reveal a coloured back face.

The `void tile.offsetWidth` trick in `shakeTiles` forces a browser reflow to reset the animation if the same row is shaken twice in a row (e.g. two consecutive invalid submissions). Without it, adding the class a second time would have no visual effect.

### Keyboard

The on-screen keyboard mirrors QWERTY layout across three rows. Keys start at `#818384` (neutral grey) and are upgraded — never downgraded — as guesses are submitted:

```
absent < present < correct
```

A key that was previously marked `present` can be upgraded to `correct` if a later guess places it in the right position. A key will never be downgraded from `correct` to `present` or `absent`, even if a subsequent guess uses the letter in a non-scoring way. This is enforced by the conditional class-upgrade logic in `revealRow`.

---

## 4. Game Logic & Algorithms

### Scoring Algorithm (`scoreGuess`)

The core algorithm scores a guess against the answer and returns an array of five states: `'correct'`, `'present'`, or `'absent'`. The naive approach of a single pass has a well-known edge case: if the answer is `"abbey"` and the guess is `"keeps"`, the first `e` should be `present` but the second `e` should be `absent` (since the answer only contains one `e`). A single-pass approach can double-count letters. This implementation uses a two-pass strategy:

**Pass 1 — Correct positions:**
```
For i in 0..4:
  if guess[i] == answer[i]:
    result[i] = 'correct'
    mark answer[i] as used
    null out guess[i] to prevent reuse
```

**Pass 2 — Present letters (using remaining unmatched letters):**
```
For i in 0..4:
  skip if result[i] is already 'correct'
  For j in 0..4:
    if answer[j] not used AND guess[i] == answer[j]:
      result[i] = 'present'
      mark answer[j] as used
      break
```

Any position not set by either pass remains `'absent'`. This correctly handles duplicate letters in both the guess and the answer.

### Word Validation

Before scoring, submitted guesses are checked against `VALID_WORDS`, a `Set` constructed from `WORD_LIST`. Set lookup is O(1) average case, compared to O(n) for an array `.includes()`. With ~530 words this is not a performance concern, but it is the semantically correct data structure for membership testing.

### Daily Word Selection

```
dayIndex = floor(epoch_ms / 86_400_000) % word_list_length
```

`epoch_ms / 86_400_000` converts the Unix epoch (milliseconds) to a count of whole days since Jan 1 1970 UTC. Modulo the word list length produces an index that cycles through the list. The result is deterministic — any two users opening the app on the same UTC calendar day will receive the same word.

**Limitation:** The word list is 530 words, so the cycle repeats every 530 days. A production implementation would use a curated list of ~2,000+ words with a higher-quality shuffle or a server-side seed.

### Game Lifecycle

```
initGame()
    │
    ▼
pickWord() → answer
buildBoard() → tiles[][]
buildKeyboard()
    │
    ▼
[Input loop]
    │
    ├── addLetter()     → update tile text + data-letter
    ├── deleteLetter()  → clear tile text + data-letter
    └── submitGuess()
            │
            ├── validate length (< 5 → shake + message)
            ├── validate word (not in set → shake + message)
            └── scoreGuess() → revealRow()
                        │
                        ├── flip animation per tile (staggered)
                        ├── apply result class per tile
                        ├── upgrade keyboard key colours
                        └── post-animation:
                                ├── WIN  → bounce + showEndModal(true)
                                └── LOSS → showEndModal(false) if row 6
```

---

## 5. Production Readiness — Open Questions & Future Work

The current implementation is a functional prototype. Shipping it as a production product would require work across several dimensions. The questions and tasks below represent the major open areas.

---

### 5.1 Word List Quality

- **Who curates the word list?** The current 530-word list was generated programmatically. A production list requires human curation to remove offensive words, proper nouns (e.g. "texas"), archaic words unfamiliar to a general audience, and words that are too easy or too hard.
- **What is the target vocabulary level?** Should the list target native speakers, or be accessible to non-native English speakers?
- **How large should the answer pool vs. the valid-guess pool be?** The NYT Wordle uses a smaller curated ~2,300-word answer list and a larger ~13,000-word valid-guess list. Currently both are the same set.
- **How should duplicate handling work?** `"comic"` currently appears twice in the word list (line 258). This bug means it could be the answer two days in a row. Deduplication must be enforced.

---

### 5.2 Persistence & State

- **There is currently no state persistence.** Refreshing the page resets the game. A production app must save game state (current guesses, result) to `localStorage` so a player can close the tab and return.
- **How should "already played today" be handled?** If the player has already solved or exhausted today's puzzle, re-opening the app should show the completed board, not a fresh game.
- **Should game statistics be tracked?** Win streak, guess distribution histogram, and win percentage are core features of the original Wordle. Where should these be stored — `localStorage` only, or synced to a server account?
- **What happens when the word list is updated?** If the list is reordered or words are added/removed, all existing day-indices shift, breaking consistency for users mid-streak.

---

### 5.3 Server-Side Architecture

- **Should the answer be server-side?** Shipping the answer in client-side JavaScript means a player can open DevTools, inspect `answer`, and trivially cheat. A production system would keep the answer on the server and only accept guess submissions, returning scores — never the word itself.
- **What API shape is needed?** Minimum: `POST /guess { date, word } → { result: ['correct'|'present'|'absent'] }`. Optionally: `GET /state { date } → current board state for logged-in user`.
- **How should the daily word be seeded on the server?** Options include a pre-generated schedule in a database, a seeded PRNG keyed on date, or a content-management interface for editors.
- **What are the rate limiting and abuse vectors?** A brute-force client could POST all 530 words in milliseconds to discover the answer. Server-side rate limiting (e.g. max 6 guesses per user per day) is required.

---

### 5.4 Accessibility (a11y)

- **Screen reader support is absent.** Tile colour conveys all feedback, which is inaccessible to blind users. Each tile needs an `aria-label` updated on reveal (e.g. `"S — correct"`), and the board needs `role="grid"` with appropriate ARIA grid semantics.
- **Keyboard focus management** is not implemented for the on-screen keyboard. Focus should be managed or the on-screen keyboard should be `aria-hidden="true"` if physical keyboard is the primary input.
- **Colour-blind mode** is a named feature of the original NYT Wordle. The green/yellow colour scheme is invisible to deuteranopes. An alternative palette (orange/blue) or pattern fills on tiles should be offered.
- **Is the font size responsive?** On very small screens (< 320px) tiles may overlap. The fixed 350px board width should become responsive using `min()` or viewport units.

---

### 5.5 Internationalisation (i18n)

- **Is English the only language?** Wordle has been adapted for Spanish, French, Portuguese, and dozens of other languages. Should this app support multiple languages, and if so, what is the architecture for pluggable word lists and keyboard layouts?
- **How should non-ASCII characters be handled?** Some languages require accented characters (é, ñ, ü). The current keyboard, scoring, and tile rendering only handle ASCII `a–z`.

---

### 5.6 Testing

- **There are no automated tests.** Before shipping, the scoring algorithm (`scoreGuess`) in particular requires a comprehensive unit test suite covering:
  - Duplicate letters in the answer
  - Duplicate letters in the guess
  - All-correct guess
  - All-absent guess
  - Mixed correct/present/absent
- **What is the test framework?** Options for a framework-free JS project include Vitest (zero config), Jest, or a simple Node.js `assert`-based test file.
- **Is there a visual regression testing strategy?** CSS animations and tile colour states could be captured with Playwright or Puppeteer screenshot tests.

---

### 5.7 Performance & Bundle

- **Performance is not currently a concern** — the page is a single 50KB HTML file with no network requests after initial load. If the app moves to a framework or adds features (images, fonts, analytics), a bundle size budget and Lighthouse performance baseline should be established.
- **Should the word list be loaded lazily?** For a large valid-guess dictionary (10,000+ words) the list should not be inlined in the HTML. It should be fetched from a static JSON file or served from the API.
- **What is the caching strategy?** A service worker could cache the app shell for offline play, which would also enable PWA installation on mobile home screens.

---

### 5.8 DevOps & Deployment

- **Where does this deploy?** Options include GitHub Pages (static, free), Netlify, Vercel, or an S3 + CloudFront setup. If a server-side API is added, a containerised backend (Docker + cloud run) or serverless functions (AWS Lambda, Cloudflare Workers) would be appropriate.
- **Is there a CI/CD pipeline?** A minimal pipeline would run linting and tests on every pull request, and deploy to a preview URL for review.
- **What are the monitoring and alerting requirements?** At minimum: uptime monitoring, JavaScript error tracking (e.g. Sentry), and analytics to observe daily active users and guess distribution.

---

### 5.9 Legal & Ethical

- **Trademark:** "Wordle" is a registered trademark of The New York Times Company. A public-facing deployment under the name "Wordle" would likely infringe on this trademark. The app would need to be renamed.
- **Word list licensing:** Any word list derived from a copyrighted source (e.g. the NYT Wordle list) may carry licensing restrictions. The list should either be independently authored or sourced from a public-domain corpus.

---

*Document version 1.0 — generated 2026-04-21*
