# Run Dry: context for Claude Code

A category-naming game against a draining clock. `index.html` is the whole prototype: styles, 24 word lists, game logic and UI in one file. It began as a Claude artifact.

## Rules that are settled

- Reward depth of knowledge, not typing speed or obscurity. One point per answer; common answers count the same as rare ones.
- Clock: start with 10s, bank capped at 15s. Each answer adds 3s, dropping by 1s after every 5 answers, never below 1s (`STD`, `CAP`, `add`).
- The clock starts immediately, with no get-ready pause.
- One category a day by default, the same for everyone (`daily`).
- Categories are general interest, not niche or personal to anyone.
- An answer is accepted as soon as it is complete, unless a longer answer starts the same way (`auto`). Spelling is forgiving (`match`).
- Every answer stays visible for the whole round; lettering shrinks to fit (`fit`).
- Sharing never reveals the category or the answers.
- Share bars and the share picture use a fixed time scale (one bar is 5 seconds, the picture is 60 seconds wide), so a short round looks short. Never stretch a round to fill the width.
- On a normal website the share text carries a link, `#<code>`, that opens on the challenge. Inside Claude it falls back to the code alone.
- Duel: a tank each, alternate turns, first to run dry loses the round, best of three.

## Look

- Near-white `#f4f1ff`, water `#3d22e0`, coral `#e23c1c`. Always light, even in dark mode.
- It is water, not ink. The falling level is the main warning; it does not change colour.
- Anton capitals only for the player's own words and the logo. Archivo for all other UI.
- The end-of-round graphic is a smooth spline (`swell`), never a sawtooth.

## Things to know

- Challenge codes use a category's position in `SHOPS` ("shop" is a leftover name from an earlier theme). Append new categories; never reorder.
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
