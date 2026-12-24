# Run Dry: context for Claude Code

A category-naming game against a draining clock. `index.html` is the whole prototype: styles, 24 word lists in English and Spanish, game logic and UI in one file. It began as a Claude artifact.

## Rules that are settled

- Reward depth of knowledge, not typing speed or obscurity. One point per answer; common answers count the same as rare ones.
- Clock: start with 10s, bank capped at 15s. Each answer adds 4s, dropping by 1s after every 5 answers, never below 1s (`STD`, `CAP`, `add`).
- The clock starts immediately, with no get-ready pause.
- One category a day by default, the same for everyone (`daily`).
- Categories are general interest, not niche or personal to anyone.
- An answer is accepted as soon as it is complete, unless a longer answer starts the same way (`auto`). Spelling is forgiving (`match`).
- Every answer stays visible for the whole round; lettering shrinks to fit (`fit`).
- Sharing never reveals the category or the answers.
- Duel: a tank each, alternate turns, first to run dry loses the round, best of three.

## Look

- Near-white `#f4f1ff`, water `#3d22e0`, coral `#e23c1c`. Always light, even in dark mode.
- It is water, not ink. The falling level is the main warning; it does not change colour.
- Anton capitals only for the player's own words and the logo. Archivo for all other UI.
- The end-of-round graphic is a smooth spline (`swell`), never a sawtooth.

## Things to know

- Challenge codes use a category's position in `SHOPS` ("shop" is a leftover name from an earlier theme). Append new categories; never reorder.
- English and Spanish share one page. `EN` and `ES` hold the lists; `SHOPS` points at the current one. Both must keep the same categories in the same order: codes, the daily pick and ids depend on it.
- Interface text: `tx(english, spanish)` in the script, `data-es` (and `data-es-placeholder`, `data-es-aria-label`) in the HTML. Add both languages whenever text changes.
- Language comes from `?lang=es` or `?lang=en`, then the last choice, then the browser (`setLang`).
- Spanish lists accept words from Spain and Latin America. Scores are kept apart by language: Spanish storage keys start `fs-es-`.
- `daily` assumes exactly 24 categories. Change it when the list grows.
- "Make your own" and "Ask Claude to judge" use `window.claude`, which only exists inside Claude. They hide themselves elsewhere.
- On phones the page assumes the keyboard covers the lower half unless the browser says otherwise (`visible`). Not yet checked on real devices.
- Storage keys are prefixed `fs-`. Changing the clock means renaming the best-score and daily keys, or old scores mix with new.

## Suggested architecture (proposed, not yet agreed)

TypeScript and Next.js on Vercel. In this order:

1. Pull clock, matching, scoring, daily pick and codes into plain TypeScript modules with unit tests. No React or DOM in them.
2. Move word lists to data files with stable ids, so codes no longer depend on order.
3. Rebuild the UI as components. Keep the water animation on `requestAnimationFrame`, outside React state.
4. Give each challenge a link (`/c/<code>`) with its own preview image.
5. Add server routes for AI judging and custom categories. The API key stays on the server, with rate limits.
6. Then a database for scores and a leaderboard. Check submitted answers on the server.

Do not change the rules or the look while restructuring. Compare against `index.html` as the reference.
