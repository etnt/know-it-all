# Know-It-All — Implementation Plan

> A self-contained, single-file HTML trivia game with a cool visual identity and playful audio effects.

---

## 1. Project Overview

**Goal:** Build a fully playable, turn-based trivia game for 2–6 players in a single `index.html` file — no build step, no external dependencies, works offline.

**Deliverable:** `index.html` containing all HTML, CSS, and JavaScript inline.

**Design pillars:**
| Pillar | Description |
|---|---|
| **Self-contained** | One file, zero external requests (except optional API fallback) |
| **Cool visuals** | Dark neon aesthetic, smooth animations, responsive layout |
| **Fun audio** | Web Audio API-generated sound effects (no audio files needed) |
| **Robust state machine** | Clean phase transitions, no dead ends |
| **Multi-lingual UI** | Inline English, Swedish, Spanish, German, and French dictionaries; optional cached question translation |

---

## 2. Technical Architecture

### 2.1 Single-File Structure

```
index.html
├── <head>
│   ├── <meta> viewport, charset, title
│   └── <style>  …all CSS… (~400 lines)
├── <body>
│   ├── #setup-screen      (player config)
│   ├── #game-screen       (topic + question + scoreboard)
│   ├── #winner-screen     (celebration)
│   ├── #pass-modal        (pass-and-play confirmation)
│   └── <script> …all JS… (~600 lines)
│       ├── CONFIG & DATA   (QUESTIONS, I18N, topics, colors)
│       ├── I18N            (Five pre-defined UI language dictionaries)
│       ├── QUESTION SERVICE (local bank + batched API cache)
│       ├── AUDIO ENGINE    (Web Audio API synth)
│       ├── STATE           (game state object)
│       ├── RENDERERS       (DOM update functions per screen)
│       ├── STATE MACHINE   (phase transitions)
│       └── INIT            (event listeners, boot)
```

### 2.2 State Object

```javascript
const state = {
  phase: 'setup',              // 'setup' | 'topic' | 'question' | 'resolve' | 'winner'
  players: [],                 // [{ name, nameIsDefault, avatar, score, color }]
  currentPlayerIndex: 0,
  targetScore: 5,
  selectedTopic: null,
  currentQuestion: null,       // { q, answers[], correctIndex, asked: bool }
  usedQuestions: new Set(),    // track asked question IDs
  soundEnabled: true,
  language: 'en',               // saved preference or English default: en|sv|es|de|fr
  liveEnabled: false,           // enable only with the optional API module
};

const liveCache = new Map();     // optional per-topic API cache; empty in MVP
```

### 2.3 State Machine Diagram

```
     ┌─────────┐   Start    ┌──────────┐
     │  SETUP  │ ─────────▶ │  TOPIC   │ ◀────────┐
     └─────────┘            └────┬─────┘          │
                                 │ pick topic     │ next turn
                                 ▼                │
                           ┌───────────┐          │
                           │ QUESTION  │          │
                           └─────┬─────┘          │
                                 │ answer         │
                                 ▼                │
                           ┌───────────┐  no win  │
                           │  RESOLVE  │ ─────────┘
                           └─────┬─────┘
                                 │ win!
                                 ▼
                           ┌───────────┐
                           │  WINNER   │ ──▶ Play Again ──▶ SETUP
                           └───────────┘
```

---

## 3. Visual Design

### 3.1 Aesthetic: "Neon Game Night"

| Element | Choice |
|---|---|
| **Background** | Deep dark gradient (`#0f0c29 → #302b63 → #24243e`) with subtle animated particles/stars |
| **Accent colors** | Neon cyan `#00f5ff`, magenta `#ff00e5`, lime `#b6ff00`, amber `#ffb800` |
| **Typography** | Google-system stack: `'Segoe UI', system-ui` for body; bold, wide-tracking headers |
| **Cards/Panels** | Glassmorphism: `backdrop-filter: blur(12px)`, semi-transparent white borders, soft glow shadows |
| **Buttons** | Large, rounded, gradient fills with hover lift + glow; answer buttons color-coded (A=cyan, B=magenta, C=lime, D=amber) |
| **Animations** | CSS transitions + keyframes: screen fade/slide, button pop on hover, correct-answer pulse, wrong-answer shake, confetti burst on win |

### 3.2 Screen Layouts

**Setup Screen**
- Centered card with game logo/title (animated gradient text)
- Participant count selector (2–6 players or teams) → rows with a color dot, avatar preview/picker, name input, and 🎲 randomize button
- Winning score slider or stepper (default 5, range 3–15)
- Sound toggle 🔊/🔇 and five-language selector
- Big "START GAME" button

**Game Screen**
- Top bar: scoreboard chips for each participant (avatar, name, score, color); active player highlighted with glow + bounce
- Center panel swaps between:
  - *Topic selection:* active participant's avatar/name above a grid of topic cards with icons + remaining question counts
  - *Question view:* topic badge, question text (large), 2×2 grid of answer buttons
- Bottom: subtle progress indicator (questions asked / total)

**Winner Screen**
- Full-screen confetti canvas animation
- Large winning avatar with bounce/glow + "🏆 [Player/Team Name] WINS!"
- Final scoreboard with every participant's avatar
- "Play Again" button

**Pass Modal** (optional feature)
- Overlay: "[Avatar] Pass the device to **[Next Player/Team]**" + "I'm Ready" button

### 3.3 Responsive Behavior

- Mobile-first: single column, stacked answer buttons on narrow screens
- Setup rows stack without horizontal overflow; scoreboard chips wrap or scroll horizontally
- `clamp()` for fluid font sizes
- Touch-friendly hit targets (min 48px), including avatar choices

### 3.4 Player/Team Names & Avatars

- Use an inline emoji set such as `["🦊", "🐼", "🦁", "🐸", "🐙", "🦄", "🤖", "👽", "🐝", "🦖", "👾", "🎃"]`; no image assets or network requests.
- Assign unique random avatars and distinct colors from a six-color palette by default. The 🎲 button randomizes the participant's avatar/color without changing their name.
- Label the input **"Player or team name"**. Trim names, cap them at 24 characters, and use a localized `Player N` fallback when blank; render names with safe text APIs. Track generated names separately from custom names so defaults follow language changes and rematches while custom names remain unchanged.
- Build the picker as an accessible radio-style group with accessible labels, keyboard focus, a visible selected state, and large touch targets. Selection gets a glow/bounce animation and a playful pop sound.
- Each participant can represent an individual or a team; separate team-scoring mechanics are not part of the MVP. Carry the chosen avatar through every scoreboard, turn prompt, pass modal, and winner celebration.

---

## 4. Audio Engine (Web Audio API)

No audio files — all sounds synthesized procedurally for zero dependencies.

### 4.1 Sound Design

| Event | Sound | Synthesis |
|---|---|---|
| **Button hover** | Soft tick | Short sine blip, 800Hz, 30ms |
| **Button click** | Pop | Square wave, pitch drop 600→300Hz, 80ms |
| **Avatar select/randomize** | Bubbly pop | Short sine pitch rise with a soft secondary blip, 120ms |
| **Correct answer** | Happy arpeggio | 3 ascending sine notes (C5→E5→G5), 100ms each |
| **Wrong answer** | Sad trombone-ish | Descending sawtooth (300→150Hz) with vibrato, 400ms |
| **Turn pass** | Whoosh | Filtered noise sweep, 200ms |
| **Win** | Fanfare + applause | 5-note arpeggio, filtered crowd swell, and 44 randomized claps over ~2.8s |
| **Game start** | Power-up | Rising sweep 200→1200Hz, 300ms |

### 4.2 Implementation Sketch

```javascript
const AudioEngine = {
  ctx: null,
  init() { this.ctx = new (window.AudioContext || window.webkitAudioContext)(); },
  tone({ freq, type = 'sine', duration = 0.1, gain = 0.15, slideTo = null }) {
    if (!state.soundEnabled) return;
    const osc = this.ctx.createOscillator();
    const g = this.ctx.createGain();
    osc.type = type;
    osc.frequency.setValueAtTime(freq, this.ctx.currentTime);
    if (slideTo) osc.frequency.exponentialRampToValueAtTime(slideTo, this.ctx.currentTime + duration);
    g.gain.setValueAtTime(gain, this.ctx.currentTime);
    g.gain.exponentialRampToValueAtTime(0.001, this.ctx.currentTime + duration);
    osc.connect(g).connect(this.ctx.destination);
    osc.start(); osc.stop(this.ctx.currentTime + duration);
  },
  correct()   { [523, 659, 784].forEach((f, i) => setTimeout(() => this.tone({ freq: f }), i * 100)); },
  wrong()     { this.tone({ freq: 300, type: 'sawtooth', duration: 0.4, slideTo: 150 }); },
  click()     { this.tone({ freq: 600, type: 'square', duration: 0.08, slideTo: 300 }); },
  win()       { [523, 659, 784, 1047, 1319].forEach((f, i) => setTimeout(() => this.tone({ freq: f, duration: 0.2 }), i * 120)); },
  // … hover, whoosh, powerUp similar
};
```

> **Note:** AudioContext requires a user gesture to start — initialize on first click (the Start Game button).

---

## 5. Question Data & Internationalization

### 5.1 Hardcoded Question Bank (offline-first)

```javascript
const QUESTIONS = {
  "Science": [
    { id: "sci1", q: "What planet is known as the Red Planet?",
      answers: ["Venus", "Mars", "Jupiter", "Mercury"], correct: 1 },
    // … 8–10 per topic
  ],
  "History": [ /* … */ ],
  "Movies":  [ /* … */ ],
  "Music":   [ /* … */ ],
  "Sports":  [ /* … */ ],
  "Geography": [ /* … */ ],
};
```

**Targets:** 14 topics × 8 questions = 112 questions minimum. Each question gets a unique `id` for the current-game `usedQuestions` Set and the persistent `askedHistory` Set.

**Cross-game history:** Asked IDs are saved immediately in `localStorage` under `know-it-all:asked-history:v1` and excluded from subsequent games, including after browser reloads. Current-game progress remains separate. When all 112 questions have been asked, Start is disabled and a confirmed history reset is offered. If storage is unavailable, history still works in memory for the current session.

### 5.2 OpenTDB Batch and Cache (implemented)

Two distinct modes are available. Online mode is enabled by default and uses only cached OpenTDB questions. Offline mode uses only the 112 built-in questions. The persisted setup toggle controls the mode and prevents new API requests when offline.

- Map the 14 local topics to OpenTDB categories: Science 17, History 23, Movies 11, Music 12, Sports 21, Geography 22, Books 10, Animals 27, Arts 25, General Knowledge 9, Computer games 15, Television 14, Mythology 20, and Vehicles 28.
- Fetch `https://opentdb.com/api.php?amount=20&category=<id>&type=multiple` when a topic has fewer than 10 available cached OpenTDB questions. Never select local questions in online mode. Start the refill in the background when possible and await it only when the cache is empty. Background refills do not show the loading message.
- Share one in-flight request per topic. Use a 10-second abort timeout and a 30-second backoff after network errors, HTTP errors including 429, nonzero API response codes, and duplicate-only batches.
- Decode HTML entities, shuffle the four answers, and record the correct index. Generate stable `live-<hash>-<hash>` IDs from the question and correct answer so history works across sessions.
- Deduplicate against the local bank, current cache, current-game IDs, and persistent asked history. This keeps OpenTDB results from overlapping the built-in bank. Render all API text with safe text APIs.
- Persist normalized questions and timestamps in `localStorage` under `know-it-all:live-cache:v1`, with at most 60 questions per topic. Validate restored data and never serialize pending Promises or abort controllers.
- Preserve cache and asked history across rematches and reloads. An explicit history reset makes cached questions eligible again.
- Use `topicRun` tokens to ignore stale async selections. Show loading and error states without blocking other topics or the End game action.

### 5.3 Pre-defined UI Languages

Ship **English (`en`), Swedish (`sv`), Spanish (`es`), German (`de`), and French (`fr`)** UI dictionaries inline. These pre-defined languages cover interface text; they do **not** automatically translate question content.

```javascript
const I18N = {
  en: {
    startGame: "Start game",
    selectTopic: "Choose a topic",
    playAgain: "Play again"
  },
  sv: {
    startGame: "Starta spelet",
    selectTopic: "Välj ämne",
    playAgain: "Spela igen"
  },
  es: {
    startGame: "Iniciar partida",
    selectTopic: "Elige un tema",
    playAgain: "Jugar de nuevo"
  },
  de: {
    startGame: "Spiel starten",
    selectTopic: "Thema auswählen",
    playAgain: "Erneut spielen"
  },
  fr: {
    startGame: "Commencer la partie",
    selectTopic: "Choisir un thème",
    playAgain: "Rejouer"
  }
};

function t(key) {
  return I18N[state.language]?.[key] ?? I18N.en[key] ?? key;
}
```

- Add a setup/settings language selector labeled **English**, **Svenska**, **Español**, **Deutsch**, and **Français**. Use English for new players and restore the saved preference on later visits. Do not infer the language from the browser locale.
- Update `<html lang>` whenever the language changes and persist the preference with `try/catch`. Use `data-i18n` attributes for static labels and `t()` for dynamic messages.
- Localize every screen, scoreboard label, answer-feedback message, pass modal, error message, and winner screen. Missing keys in any non-English dictionary fall back to English.
- Switching languages must not reset the game, change scores, or reorder the current answers. Insert player names with safe text APIs rather than HTML strings.
- Keep player/team names and proper nouns unchanged; avatar emoji are language-neutral, while picker labels and default participant names are localized. A human-reviewed Swedish question pack can be added separately for higher-quality offline content.

### 5.4 Optional On-Device Question Translation

Question translation is **opt-in and off by default**. It uses the browser's built-in Translator API when available and automatically falls back to [MyMemory](https://mymemory.translated.net/) when native translation is missing or fails. This supports iPad Safari and other browsers without the native API. No credentials, backend proxy, unofficial Google endpoint, or player data are involved.

1. Use English (`en`) as the source language and the selected UI language as the target. English questions need no translation. First use may require the browser to download a language pack; the core game remains fully playable offline without it.
2. Translate the question and all four answers in one async run, preserving their exact array positions and correct-answer index. Show a translating indicator and disable answers while pending.
3. On success, show translated text as the main content and keep the **original English question and every original answer in small print**. Mark the question as translated.
4. Cache complete successes in memory. Cache keys include the question ID, source/target languages, engine version, and the **exact question/answer text order**, preventing mismatches when a repeated question is shuffled differently.
5. Offer **Use original** while pending. Cancellation and all phase/preference changes invalidate the run token so late results cannot replace text. Failure restores keyboard focus, shows a warning, and enables the original English answers.
6. Language or toggle changes before answering start a fresh translation run. Lock both controls during the short answer-reveal phase so answered text never changes mid-resolution.
7. Cancel pending work on turn advancement, reset, resume, and winner announcement. Preserve the opt-in preference across rematches; keep the translation cache in memory only.
8. For MyMemory, translate the five strings sequentially with a short delay, a 500-byte limit per string, a 10-second timeout, and response-status and quota-warning checks. Anonymous usage has daily limits. Cache each translated string as well as the complete order-safe question result.
9. Never include player/team names in translation payloads. Mark the app, modals, turn headings, winner title, and dynamic name elements with `translate="no"` / `notranslate` so automatic page translation cannot rename players.

---

## 6. Core Game Loop Implementation

### 6.1 Phase Functions

| Function | Responsibility |
|---|---|
| `initSetup()` | Render participant name/avatar inputs, bind picker/randomizer and start button |
| `startGame()` | Populate `state.players`, hide setup, show game, → `showTopicSelection()` |
| `showTopicSelection()` | Render topic buttons; disable exhausted topics; highlight active player |
| `selectTopic(topic)` | Pick a local/cached unasked question, refilling low caches in batches → `showQuestion()` |
| `showQuestion()` | Render question + 4 answer buttons, enable clicks |
| `handleAnswer(index)` | Lock buttons, evaluate, play sound, → `resolveTurn(correct)` |
| `resolveTurn(correct)` | Update score, check win, highlight correct answer on wrong (1.5s), → next phase |
| `nextTurn()` | Advance `currentPlayerIndex`, optionally show pass modal, → `showTopicSelection()` |
| `showWinner()` | Confetti + fanfare + large winning avatar + final scores |
| `resetGame()` | Clear state, → `initSetup()` |

### 6.2 Key Logic Snippets

**Random unasked question with batched cache refill:**
```javascript
function getAvailableQuestions(topic) {
  const cached = liveCache.get(topic)?.questions ?? [];
  return [...QUESTIONS[topic], ...cached]
    .filter(q => !state.usedQuestions.has(q.id));
}

async function pickQuestion(topic) {
  let pool = getAvailableQuestions(topic);

  if (state.liveEnabled && pool.length < 5) {
    const pending = ensureLiveQuestions(topic, TOPIC_CATEGORIES[topic]);
    if (pool.length === 0) await pending; // block only when necessary
    pool = getAvailableQuestions(topic);
  }

  if (pool.length === 0) return null; // local + live sources exhausted
  const q = pool[Math.floor(Math.random() * pool.length)];
  state.usedQuestions.add(q.id);
  return q;
}
```

**Answer resolution:**
```javascript
function handleAnswer(selectedIndex) {
  state.phase = 'resolve';
  disableAnswerButtons();
  const correct = selectedIndex === state.currentQuestion.correct;

  if (correct) {
    AudioEngine.correct();
    state.players[state.currentPlayerIndex].score++;
    markButton(selectedIndex, 'correct');
    setTimeout(() => checkWinOrNext(), 800);
  } else {
    AudioEngine.wrong();
    markButton(selectedIndex, 'wrong');
    markButton(state.currentQuestion.correct, 'correct-reveal');
    setTimeout(() => checkWinOrNext(), 1500); // learn the answer
  }
}

function checkWinOrNext() {
  const p = state.players[state.currentPlayerIndex];
  if (p.score >= state.targetScore) return showWinner();
  nextTurn();
}
```

---

## 7. Optional Features (Post-MVP)

| Feature | Effort | Notes |
|---|---|---|
| **localStorage persistence** | Low | Save `state` JSON after each turn; offer "Resume game?" on load |
| **Pass-and-play modal** | Low | Overlay between turns: "[Avatar] Pass to [Name]" + ready button |
| **OpenTDB API** | Implemented | Batches of 20, persistent per-topic cache, deduplication, backoff, and offline fallback; see §5.2 |
| **Five-language UI** | Low | Inline English, Swedish, Spanish, German, and French dictionaries; selector and saved preference; see §5.3 |
| **Browser and MyMemory translation** | Implemented | Native translation with MyMemory fallback for iPad Safari, original small print, order-safe cache, and source fallback; see §5.4 |
| **Timer per question** | Medium | 15s countdown bar; timeout = wrong answer |
| **Streak bonus** | Low | +2 points for 3 correct in a row, with special sound |

---

## 8. Implementation Order

### Phase 1 — Skeleton (MVP core loop)
1. [ ] HTML structure: 3 screens + modal, hidden/shown via `.active` class
2. [ ] CSS reset + dark theme base + layout for all screens
3. [ ] `state` object + `QUESTIONS` data (start with 3 topics × 5 questions)
4. [ ] Setup screen logic: participant count, name inputs, inline avatar picker/randomizer, color assignment, target score, start button
5. [ ] Topic selection rendering + exhaustion disabling
6. [ ] Question rendering + answer handling
7. [ ] Turn resolution + win check + winner screen
8. [ ] **Milestone:** Playable end-to-end game (ugly but functional)

### Phase 2 — Visual Polish
9. [ ] Glassmorphism panels, neon accents, gradient title
10. [ ] Screen transition animations (fade/slide)
11. [ ] Button hover/press effects, answer color-coding
12. [ ] Correct/wrong answer animations (pulse, shake)
13. [ ] Scoreboard with avatars and active-player highlight
14. [ ] Winner screen with large avatar and confetti (canvas or CSS particles)
15. [ ] Responsive tuning (mobile + desktop)
16. [ ] **Milestone:** Looks cool, feels smooth

### Phase 3 — Audio & Delight
17. [ ] `AudioEngine` module (init on first gesture)
18. [ ] Wire sounds: click, hover, avatar select/randomize, correct, wrong, win, turn-pass
19. [ ] Sound toggle in UI, persisted preference
20. [ ] **Milestone:** Full sensory experience

### Phase 4 — Extras (optional)
21. [x] Expand question bank to 14 topics × 8 questions
22. [ ] localStorage save/resume
23. [ ] Pass-and-play modal
24. [x] OpenTDB integration with batched fetches, persistent per-topic cache, request deduplication, and failure backoff

### Phase 5 — Internationalization
25. [ ] Add inline English, Swedish, Spanish, German, and French UI dictionaries, `t()` helper, language selector, English default, and saved preference
26. [ ] Localize every screen/modal and dynamic message; set `<html lang>` and preserve game state on language changes
27. [ ] Optional: add a human-reviewed Swedish question pack
28. [ ] Optional: add opt-in browser question/answer translation with original small print, order-safe caching, cancellation, and source-language fallback
29. [ ] Final QA: edge cases (exhausted topics, refresh mid-game, rapid clicking, language switching, translation failures)

---

## 9. Testing Checklist

- [ ] 2 and 6 players/teams work, including name/avatar setup and scoreboard rendering
- [ ] Blank names receive localized defaults; long names are validated and rendered safely
- [ ] Avatar picker/randomizer works with keyboard and touch; avatars appear in turn prompts, pass modal, and winner screen
- [ ] Target score 3 and 15 both reachable
- [ ] Topic button disables when all questions used
- [ ] All topics exhausted → graceful message (no softlock)
- [ ] One API batch serves multiple turns; no request is made for every question
- [ ] Rapid topic selections share one in-flight request per topic
- [ ] HTTP 429, API errors, and offline mode fall back to local questions without blocking play
- [ ] Current-game progress resets correctly, while cross-game asked history is preserved unless explicitly reset
- [ ] Asked questions remain excluded after Play Again and browser reload
- [ ] Exhausting all 112 questions disables Start and the confirmed history reset restores the bank
- [ ] Wrong answer shows correct answer for ~1.5s
- [ ] Winner screen triggers at exactly `targetScore`
- [ ] Play Again fully resets state
- [ ] Names and avatars persist through save/resume and reset consistently on Play Again
- [ ] Sound toggle mutes/unmutes all effects
- [ ] Rapid double-click on answers doesn't double-score
- [ ] Mobile viewport (375px) is fully usable
- [ ] Offline mode and network failures keep local questions playable; disabling Online questions makes no API requests
- [ ] OpenTDB fetches batches of 20 below 10 unasked questions, shares in-flight requests, and reuses its persistent cache after reload
- [ ] Background refills show no loading message; the message appears only for an empty-cache fetch
- [ ] OpenTDB deduplication, live-ID history, 429 backoff, and duplicate-only backoff prevent repeats and retry hammering
- [ ] Online mode never selects or falls back to local questions; offline mode uses only the built-in bank
- [ ] All five pre-defined UI languages render on every screen/modal, including accented characters (å, ä, ö, ñ, ü, é) and dynamic messages
- [ ] New players default to English, including browser locales such as sv-SE, es-MX, de-DE, and fr-CA; saved language choices persist and update `<html lang>` without resetting the game
- [ ] Missing UI translations fall back to English; offline play makes no translation requests
- [ ] Translated questions and all four answers keep the original English text visible in small print
- [ ] Translation cache keys include shuffled answer order and preserve answer/original pairings
- [ ] Cancellation, translator failure, and unsupported browsers show the source question and enable answers
- [ ] Language controls lock during resolve, and late translation results cannot change answered text
- [ ] Player names never enter translation and remain unchanged on the winner screen, even when a mock translator maps `Bodil` to `Wedding`
- [ ] MyMemory fallback translates questions and answers in a WebKit iPad profile, with original small print and no layout overflow
- [ ] MyMemory quota and network failures restore playable English without disabling future attempts

---

## 10. File Summary

| File | Purpose |
|---|---|
| `index.html` | The entire game — HTML + CSS + JS inline |
| `BACKGROUND.md` | Original spec (existing) |
| `IMPLEMENTATION_PLAN.md` | This document |

**Current implementation:** `index.html` is ~133 KB (~2,700 lines), including 112 built-in questions across 14 topics, OpenTDB batches with a persistent cache, cross-game asked history, five UI dictionaries, avatar setup, synthesized audio and applause, local save/resume, pass-and-play, and opt-in browser or MyMemory question translation with original small print. Timers and streak bonuses are not included.

---

*Let's build something fun. 🎮*
