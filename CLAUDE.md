# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

Quizrush is a single-device classroom quiz for an interactive touch board (a projector also works), where students tap their own answers: up to 30 individual players (the default mode) or 1–5 teams take equal round-robin turns on multiple-choice questions. Each quiz is one file in `public/contests/*.json`, played at `/<slug>/`; `/` lists them. It runs entirely in the browser (Vue 3 + TypeScript + Vite + Tailwind 4) and is served by GitHub Pages at https://quizrush.raghadalsaka.com.

## Commands

Node 22.12 or newer (`.nvmrc`).

```sh
npm run dev          # Vite dev server
npm run check        # type-check + lint + tests (run before handing work back)
npm run build        # vue-tsc -b && vite build -> dist/
npm run preview      # serve dist/ at http://localhost:4173
npm run lint:fix
npx vitest run tests/unit/deck.test.ts              # one test file
npx vitest run -t "replaced card goes to another"   # tests by name
```

- To check a subpath build locally: `VITE_BASE=/quizrush/ npm run build`.
- On Git Bash for Windows, prefix commands like that with `MSYS_NO_PATHCONV=1`. Without it, `/quizrush/` (and `rev:path` arguments to `git show`) are rewritten into Windows paths.
- **Don't run browser end-to-end checks unless the user explicitly asks.** This means Playwright driving a browser against `npm run preview` or the live site. They are slow, so ask before running one. `npm run check` plus `npm run build` is the default verification.

## Architecture

**Pages by path, no router or store.** `App.vue` reads the slug once from `location.pathname` (`slugFromPath`) and shows `HomeScreen` (`''`), `QuizApp` (a slug in the catalog) or `NotFoundScreen`. Links between them are plain `<a href>` full page loads, so a game never survives navigation. `QuizApp.vue` creates the single `useGame()` instance and picks the screen from `phase`. `GameScreen` receives the game through `provide`/`inject` (`gameKey`, `injectGame()`), because it needs most of the state. The other screens and the leaf components get props.

**Layers.**
- `src/utils/`: framework-free logic (validation, setup rules, deck, ranking, randomness), fully unit-tested.
- `src/composables/`: the Vue glue. `useGame` owns all state and timers; `useCountdown` is the timer.
- `src/config.ts`: every tunable (limits, timings, labels). Import from there instead of repeating numbers.

**Modes and roster.**
- `SetupInput` carries a `mode` (`'individual' | 'teams'`, `MODE_WORDS` in `config.ts` holds the wording) and a `roster` of `RosterEntry { name, emoji }`. Gameplay only ever sees that roster, so a future Google Classroom import can supply the same list; manual entry lives in `PlayerRoster.vue` (one name per line) and the team fields in `SetupScreen`.
- Individual Players is selected whenever a quiz is opened fresh; New Game returns to setup with the last mode, and each mode's fields come back from its own last game (`lastSetupByMode`), so playing Teams doesn't wipe a typed class list. Each mode keeps its own questions-per-turn value (players default to `DEFAULT_QUESTIONS_PER_PLAYER`). The mode toggle heads the settings column (its "Game settings" legend is screen-reader only), because the roster column has no height to spare in the `lg` fit.
- Internally a player is a "team" (`Team`, `teams`, `questionsPerTeam`, the deck's team index); only user-visible text changes with the mode.
- Emojis come from `EMOJI_POOL` (the same pool as QuestRush). `fillDefaultEmojis` gives entries without a pick a pool emoji nobody picked. `buildRoster` pairs names with picks. In Individual mode picks are keyed by name (`rosterKey`, also the duplicate-name check), so they follow the student when lines move. Both pickers use `EmojiSelect`.
- `AvatarBadge` draws the entry's `photo` when it has one, otherwise its emoji.
- **Google class roster** (only when built with `VITE_GOOGLE_CLIENT_ID` and `VITE_ROSTER_SHEET_ID`, see `.env.example`): Individual mode gets a Google Source / Type Names toggle under the mode toggle, with Google Source selected by default (the user's choice). Flow: Connect Google, pick a class, Start Game. The whole class loads in the sheet's row order (the user chose row order over QuestRush's `position` column) as a read-only preview (`GoogleClassRoster.vue`): no selection, editing, reordering or emoji picking.
  - The spreadsheet is QuestRush's: `classrooms` (`slug`, `name`) and `students` (`classroom_slug`, `name`, `emoji`, `photo`), columns found by header name (`src/utils/classSheet.ts`). Photos are accepted only as `data:image/(jpeg|png|webp);base64` up to `MAX_PHOTO_LENGTH` (`isPhotoUrl` in `utils/roster.ts`, applied by the parser and again by `AvatarBadge`, so no roster source can draw a link or SVG); invalid or blank emojis get pool emojis.
  - `useClassRoster` (created once in `QuizApp`, passed to `SetupScreen`) owns the source toggle, connection status, class list, loaded class and the typed list, so New Game comes back to the same class and a Google game doesn't wipe typed names. Every pick re-reads the `students` tab; a newer pick aborts the earlier download.
  - `services/googleSignIn.ts` (GIS token client, `spreadsheets.readonly`) and `services/googleSheets.ts` (`readSheetTab`, one `values/<tab>` GET). A 401 throws `GoogleConnectionExpired`, which sends setup back to Connect Google. Teacher-facing errors are `FriendlyError`s; anything else shows a generic message and goes to the console.

**Game state machine (`useGame.ts`).**
- Phases: `loading → error | setup → ready → revealing → answering ⇄ paused → resolved → ready | results → setup`. Different Card works from `answering` and `paused`.
- Every action first checks the current phase, so double clicks and actions in the wrong phase do nothing.
- Every draw increments `cardId`. Reveal timers and confirmation dialogs capture the `cardId` they were started for, and are ignored once it changes.
- `answer` and `replaceCard` check `countdown.isExpired()`, so an action that arrives after the deadline, but before the next timer tick, becomes a timeout.
- Scoring happens in exactly one place (`resolve`), guarded by the `answering` phase, so a turn can award at most one point.

**Timer (`useCountdown.ts`).** The timer counts down to a fixed deadline measured with `performance.now()`, never by counting interval ticks. A `visibilitychange` listener re-checks it when the tab returns, so a suspended tab gets no extra time. `isExpired()` is checked at answer time. The countdown only starts once the card flip has finished. `pause()` freezes the exact remaining time (not the last tick's value) and `resume()` restarts the deadline from it, so a pause never adds time; `useGame.pause` checks `isExpired()` first.

**Card reveal timing.**
- `REVEAL_MS` is derived from `FLIP_OUT_MS + FLIP_IN_MS + REVEAL_SETTLE_MS` in `config.ts`.
- `QuestionCard` passes the flip durations to CSS as the variables `--flip-out-ms` and `--flip-in-ms`. Change the timings in `config.ts`, not in `main.css`.
- Reduced motion is handled twice: by the CSS media query, and by `defaultRevealMs()`, which returns 0 so the timer starts immediately.
- The leaving card is made `inert` in `@before-leave`.

**Question selection (`src/utils/deck.ts`).** This is the subtle part.
- Two sets are tracked:
  - `exposedBy[team]`: filled when a card is revealed, including cards that are later replaced. A team never sees a question twice.
  - `consumed`: repeats-off mode only, filled when a question is answered or times out. A replaced card therefore goes back into the deck for other teams only.
- `safeCandidates` only offers questions for which every remaining turn of every team can still be filled. It checks Hall's condition as a max flow from needy teams to groups of questions that share an exposure mask, because enumerating team subsets is impossible at 30 players; `safeCandidates` runs one check per distinct mask. Masks are 32-bit, so `createDeck` refuses more than `MAX_DECK_TEAMS` (31); a test keeps `MAX_PLAYERS` under it. This filter runs on every draw, not only on Different Card. Without it, an ordinary random draw can leave a later team with no question after replacements. The randomized test in `deck.test.ts` catches that.
- The deck is a plain object inside `useGame`, not reactive state. `canReplace` is recomputed when a card becomes answerable.

**Contest loading.**
- The catalog is built at build time by the Vite plugin in `build/contestCatalog.ts`. It reads `public/contests/*.json`, runs `buildContestCatalog` (`src/utils/contestCatalog.ts`: full `validateContest` per file, unique slugs, sorted by title) and exposes `{ slug, title, category, file }[]` as `virtual:contest-catalog`. `HomeScreen` shows them under one heading per `category` (`groupByCategory`, sorted by name). A category is free text in each quiz file, with no list to maintain. Any invalid file fails the build; the dev server reloads when a file changes.
  - Because GitHub Pages has no rewrites, the plugin's `writeBundle` copies `dist/index.html` to `dist/<slug>/index.html` for every quiz and to `dist/404.html`.
  - Slugs: `^[a-z0-9]+(-[a-z0-9]+)*$`, with `assets` and `contests` reserved (top-level folders of the build).
  - Every file in the Vite config's import chain (`build/`, `contestCatalog.ts`, `validateContest.ts`) imports with explicit `.ts` extensions; without them Vite warns that the config won't load under its future native loader. `tsconfig.node.json` uses `NodeNext` resolution, so `vue-tsc -b` rejects an extension-less import anywhere in that chain.
- `src/services/contestService.ts` fetches `${import.meta.env.BASE_URL}contests/<file>` with `cache: 'no-cache'`, so edits aren't hidden behind a CDN or browser cache.
- `validateContest` checks the structure. On any failure the app shows a plain "try again" screen and logs the details with `console.error`; there is no fallback data.
- The UI is for teachers and students, so keep user-visible text free of technical terms (file names, JSON, HTTP codes). Technical details belong in the console or the README.
- Prompts keep their line breaks (`whitespace-pre-line`), and `QuestionCard` sets any prompt over `LONG_PROMPT_LENGTH` smaller so passages and their answers fit the card.
- The quizzes in the `Midterm` and `Final` categories are converted copies of QuestRush's `public/stages/midterm/*` and `public/stages/final/*` files, with titles and slugs renamed to describe their content. Their question `id`s (`g6-mid-*`, `g6-fin-*`), settings, questions and answer keys are the same, so a question fixed in one game needs the same fix in the other.
- Setup capacity (`setupRules.ts`): repeats off needs `teams × questionsPerTeam` questions; repeats on needs `questionsPerTeam` (players count as teams). A quiz file only needs one question; there is deliberately no larger minimum per file, because the setup screen limits the choices to what the quiz can fill.

**Tests (`tests/unit/`).** `helpers.ts` provides:
- `seededRandomInt` and `pickFirst`: deterministic randomness, injected through `useGame({ randomInt })`.
- `useFakeClock()`: fake timers plus a mocked `performance.now`. `advance(ms)` moves the clock and runs timers; `jump(ms)` moves the clock only, to simulate a suspended tab or a zero-crossing race.
- `runInScope`: runs a composable inside an effect scope so its cleanup can be tested.
- `makeContest`: builds test contests.

## Constraints

- No backend, accounts, persistence (not even localStorage), external data services or animation libraries. The exceptions are the cookieless Cloudflare Web Analytics beacon in `index.html` and the optional, read-only Google class roster (Google Identity Services script plus Sheets API GETs, token in memory only). Never request a Google scope that can write, and never write anything back to Google. Media assets (images, audio, video) are allowed; put them in `public/` or import them from `src/`.
- Reloading the page starts a fresh game.
- `public/favicon.png` is a 180×180 render of `public/favicon.svg` with square corners, because iOS fills transparent corners with black. Re-render it whenever the SVG changes (for example with `sharp`, run from outside the project so it doesn't become a dependency).
- The correct answer must not appear in the DOM or in styling before the question is resolved.
- TypeScript is pinned to `~6.0`, because `typescript-eslint` 8.x requires `typescript <6.1.0`. Check that before bumping.
- The top-tied teams are all celebrated, even when the top score is 0.

## Design system

The look is a bright classroom game show: a whiteboard-white stage, navy "marker" ink, and one loud element, which is the active team's color. Keep everything else quiet.

- **Tokens** live in the `@theme` block of `src/styles/main.css`:
  - Colors: `board`, `card`, `ink` (plus `ink-deep` and `ink-soft`), `rule`, `track`, and `margin` (the index-card rule under the question); the team colors `t1`–`t5`, each with a `-deep` shade, plus `t4-text` for readable sun text; `good` (with `good-deep` and `good-soft`) and `bad` (with `bad-soft`).
  - Radii: `rounded-card` for panels and the question card, `rounded-tile` for tiles, podiums, inputs and buttons.
  - Shadows: `shadow-team-edge-sm`, `-md` and `-lg` (the team-colored hard edge at 5, 6 and 8px) and `shadow-good-edge` (the +1 pill).
  - Animations: `--animate-*` tokens with their keyframes, used as `animate-stamp`, `animate-plus-one`, `animate-score-pop`, `animate-sparkle`, `animate-winner-glow` and `animate-confetti`.
  - Use these tokens only, never raw Tailwind palette colors such as indigo or slate.
- **Type:**
  - `font-display` (Bricolage Grotesque, weights 500–800) is for team names, the countdown, scores and headlines. `font-sans` (Atkinson Hyperlegible Next, 400–800) is for questions, answers and everything else.
  - Both are self-hosted in `src/assets/fonts` with their OFL licenses. Never load fonts from a CDN.
  - Use sentence case for labels and text, with no tracked uppercase labels. Button labels keep Title Case (Start Game, Different Card, Next Team). Don't append arrows to button text.
- **Team identity:** `teamThemeClass(index)` from `src/utils/teamTheme.ts` sets these CSS variables:
  - `--team`, the team's color, and `--team-deep`, its darker shade used for press edges;
  - `--team-on`, text on the team color;
  - `--team-text`, the team color made readable on white.
  - Use them via `bg-(--team)` and `text-(--team-text)`, and `teamColorVar(index)` where a plain color value is needed. Never hard-code a team color.
  - Colors follow entry order: magenta, ocean, fern, sun, grape, repeating after `TEAM_PALETTE_SIZE` entries. Each entry's chosen emoji (in `AvatarBadge`, ringed in `--team`) replaced the old per-team shapes.
  - The card cover's `.marquee-frame` draws a dashed frame in `--team-on`.
- **Shared classes:**
  - `.btn`, `.btn-primary`, `.btn-small` and `.btn-large`: a 3px ink border plus a 5px hard "press edge" that sinks on press.
  - `.panel`: a white card with a 3px ink border and a 6px ink edge.
  - `.field-input`.
  - Press edges on `.btn` and `.panel` come from `--edge` (depth) and `--edge-color`; set those rather than writing a new `box-shadow`. Team-colored surfaces use the `shadow-team-edge-*` tokens.
  - Hard press edges only go on pressable things and main panels. No soft grey shadows, no decorative gradients.
- **Layout:**
  - On `lg` every screen fits the viewport with no page scroll. The `lg` root font is capped at `100svh / 44`, so each screen is laid out to fit 44rem of height and shorter windows scale down. Setup puts team names in two columns with Start Game under the settings; results shortens the podium and puts 4th and 5th side by side. Below `lg` screens scroll as before.
  - The game screen is `h-dvh` on `lg`, with a left rail (the quiz title, the scoreboard tiles, and the teacher box absolutely positioned at the rail's bottom-left, sized to its content so it can extend past the rail) and a main column (team name and turn, the timer, the question card, whose body scrolls internally as a last resort for very long text). Below `lg` it stacks.
  - With more than `ROOMY_LAYOUT_LIMIT` (5) entries, `densityFor` turns the scoreboard crowded: smaller tiles, shown as a queue (`turnQueue`: the player answering on top, then the next turns in order, wrapping around), and on `lg` it scrolls inside the rail above the teacher box, back to the top on each turn. The results list below the podium becomes a scrolling grid the same way.
  - The teacher box exists only on `lg`. Below `lg` there is no Pause, Different Card or New Game, and Next Team / See Results appears inside the result panel (`lg:hidden`). `advanceLabel` is computed once in `GameScreen` for both.
  - The "Created by Raghad Alsaka" credit (`CreatorCredit.vue`, linking to https://raghadalsaka.com/) appears only on the home and setup screens, right-aligned on the subtitle's line ("Choose a quiz to play.", "Set up the players, ..." or "Set up the teams, ..."). Its link pads its tap area with `py-2 -my-2`, so it reaches 2.5rem without making the header taller. Links that leave the page (it, All Quizzes) never go on the game or results screens, where a stray tap would wipe the game.
  - The results podium keeps its DOM in rank order and uses flex `order` for the 2-1-3 visual.
- **Accessibility:**
  - Feedback is never color alone: ✓ and ✗ come with words, and low time shows "Hurry up!".
  - Focus is a 3px outline in `--focus-ring`: ink by default, and `--team-on` on the card cover. Keep it visible on any new surface.
  - Text on team colors must meet 4.5:1 (sun uses ink text).
- **Motion:** the card flip (timings in `config.ts`), the press sink, the ✓/✗ stamp, the result panel rising in, the +1, the score bump, the correct-answer sparkles, the winner glow and winner confetti, plus the `card-flip` and `result` Vue transitions. The global `prefers-reduced-motion` rule in `main.css` shortens every CSS animation and transition automatically; don't override it with `!important` or drive motion from JS. Purely decorative motion (each confetti piece, each sparkle, the +1) also carries `motion-reduce:hidden`.
- **Touch board:**
  - The root font size in `main.css` follows the viewport width up to 1920px and then scales the whole layout in proportion, capped by the height, so boards that report 4K CSS pixels still fill the screen. Size things in `rem` so they scale with it.
  - `<html>` has `touch-manipulation` (no double-tap zoom; pinch zoom stays for accessibility) and `overscroll-none` (no pull-to-refresh, which would reload and wipe the game). The tap highlight is off because buttons have their own press edge.
  - The game and results screens are `select-none`, so a long press doesn't select text. Setup stays selectable for its inputs.
  - Keep tap targets at least as large as today's smallest (`.btn-small`, 2.5rem) and keep anything students tap in the lower two thirds of the screen, within reach.
- **Media:** the current visuals are built from CSS, system emoji and motion only (no images in the UI). The project allows media assets; this design just doesn't use any.
- **Where styles live:**
  - Prefer Tailwind utilities in the template for color, spacing, type, layout and responsive states, using the tokens above.
  - A value with no matching utility becomes an `@theme` token when it is reused or part of the design language, otherwise an arbitrary value. Use the nearest utility only when the difference is invisible.
  - `main.css` holds only what utilities can't express cleanly: the font faces, `@theme` tokens (with the `--animate-*` keyframes inside it), base rules, the shared classes in `@layer components`, the `.team-1`–`.team-5` blocks, `.marquee-frame`, the Vue transition classes with their keyframes, and the global reduced-motion rule.
  - Keyframes used only by a Vue transition (`card-flip`, `result`) stay outside `@theme`, because Tailwind drops `@theme` keyframes that no `animate-*` utility uses. The `.team-N` classes stay plain CSS because `teamThemeClass()` builds their names at runtime, where Tailwind's scanner can't see them.
  - Write every class name as a complete literal string, including inside lookup tables, never by concatenation. A pattern repeated across components becomes a shared class (like `.btn-large`); state-dependent classes within one component go in a lookup table (like `OPTION_STYLES` and `TIMER_STYLES`).
  - A styling refactor must not change how anything looks: compare screenshots and computed styles before and after.

## Content and deployment

- The quiz files in `public/contests/` are written by the repo owner and use CRLF line endings. The validator can't tell whether an answer key is right. When the file changes, check that each question has exactly one correct option, and report ambiguous distractors rather than editing them unasked.
- `.github/workflows/deploy.yml` runs on pushes to `main` and on manual dispatch. It type-checks, lints, tests, builds with base `/` (the site lives at the domain root) and deploys `dist/`.
- The `github-pages` environment only allows `main` to deploy. There are no PR checks.
- The GitHub Pages custom domain and Cloudflare DNS (a CNAME that isn't proxied) are managed by hand in their web UIs. Don't automate or change them.
