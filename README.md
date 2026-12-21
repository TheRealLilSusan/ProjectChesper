# Chesper

A browser-based chess companion built around your public chess.com games, Lichess puzzles, and **Chesper** — an animated **blue cloud knight** mascot with a soft translucent glow, a tilted black-and-gold chess knight hat, a subtle drifting cloud trail, and **340** voiced reaction clips in `voice/`.

Everything runs locally in your browser. Stockfish 10 asm.js analyzes positions on your device, and your settings, streaks, review deck, and cached evaluations stay in `localStorage` — nothing is sent anywhere except public chess.com game lookups.

## Features

- **Puzzles (`#puzzles`)** — Daily 10-puzzle challenge (UTC-synced), Survival, Sprint, Blitz, Streak, Tactic Training by theme, spaced-repetition Review Deck, and daily missions. Puzzles come from the Lichess puzzle database (CC0).
- **My day (`#today`)** — Enter a chess.com username to see games played on any day, win/loss/draw totals, move-by-move Stockfish evaluation, a flipping evaluation bar (Black's perspective when you played Black), worst mistakes, and a shareable summary card.
- **Progress (`#progress`)** — Daily win goal and streak tracking, 30-day / 3-month rating charts per time control, percentile standing, and recent opening patterns.
- **Analyze me (`#analyze`)** — Batch-analyze recent games directly in the browser to uncover recurring mistakes and blunders.
- **Practice (`#practice`)** — Replay your own past mistakes as interactive training positions, grouped by mistake type and saved locally in your browser.
- **Play Chesper (`#play`)** — Play a game against Chesper at multiple difficulty levels as White or Black, with instant move grading, hints, undo, post-game review, and draw detection (including stalemate, insufficient material, threefold repetition, and the 50-move rule).

## Appearance & Audio

- **Black gothic ghost theme** — Defaults to deep obsidian slate with frosty ghost-blue (`#7ec8ff`) and antique gold (`#d6b267`) accents, `Cinzel` wordmark, `Inter` UI typography, and a clean **Light mode** toggle in Settings.
- **Board themes & piece sets** — Switch board themes (including SVG-filtered marble boards) and choose from **3 piece sets**: `Staunty`, `Merida`, and `Classic`.
- **Sound & Voice** — Move/feedback sound effects are synthesized in the browser with Web Audio, and Chesper's spoken reactions are loaded from **340 MP3 files** in `voice/`. Toggle SFX or Chesper's voice independently from the UI.

## Repository Structure

- `index.html` — Single-page app bundling the UI, custom logic, `chess.js` 0.10.3 (BSD-2-Clause), `Stockfish 10` asm.js (GPL-3), and embedded piece assets (including cburnett pieces by Colin M.L. Burnett, GPLv2+).
- `voice/` — 340 MP3 voice clips for Chesper's contextual reactions.
- `.nojekyll` — GitHub Pages configuration.

- **Mascot:** 15 unique pixel-aligned transparent 256×256 WebP illustrated cloud-knight sprites driven by Lissajous figure-8 idle glide, spring-interpolated 2.5D perspective turns/pitch/bank (`rotateX`/`rotateY`/`rotateZ`), volume-preserving breathing and momentum squash-and-stretch, elastic expression-swap pops, sling/inertia drag with speed-scaled cloud ribbon trails, curved parabolic piece-carry swoops, Web Audio RMS audio-synced glow/lift/bounce (with safe fallback), dynamic ground shadow, mood-shifted auras/bursts (frost/gold/coral/violet), and a gothic frosted-glass speech bubble.
