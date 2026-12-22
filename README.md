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

### Spooky Sway Update
- **Fluid ghost-tail wave:** 60fps `<canvas>` slice-wave renderer keeps the top ~65% (hat, head, eyes, face, arms) crisp and waves the bottom ~35% wispy tail with progressive quadratic sine motion and drag velocity lag (`prefers-reduced-motion` draws static).
- **Original spooky move-grade badges:** Inline gothic SVG badges (`best` four-point star, `good` crescent sparkle, `ok` silver-mist ring, `inacc` candle flame, `mistake` lightning bolt, `blunder` cute skull) pop into the destination square corner in Play Chesper and appear beside move tags and the move list.
- **Chill `OK` feedback:** `Fine` is now **`OK`** with a slightly relaxed band (`< 12.5%` win-chance drop); `Best`, `Good`, and `OK` skip the "Better was..." nudge and "Show the better move" button so suggestions only show on real `Inaccuracy`, `Mistake`, and `Blunder` moves.

### Physical Drag-Carry Update
- **4-stage piece drag in Play Chesper:** Chesper swoops to the source square, grabs & lifts a floating `.vs-carried` clone matching your active piece set (`Staunty`, `Merida`, `Classic`) with a board contact shadow and pickup puff burst, flies along a parabolic arc with live RAF-synced **pendulum swing** and telekinetic frost-blue glow, then drops with a cushioned settle (`1.16 → 0.94 → 1.0`) and landing burst.
- **Safe cancellation & reduced motion:** Starting a new game, undoing, resigning, switching tabs, or hiding Chesper immediately cancels any active carry and restores hidden board pieces cleanly (`prefers-reduced-motion` moves instantly).

### Tail Sway Visibility Fix
- Overscan `296×256` `<canvas>` (`left:-8%; width:116%`) so the sprite renders full-size with zero clipping while swaying.
- Boosted progressive tail wave (`splitFrac = 0.62`, `tn^1.45` ramp, `13–20` canvas px amplitude ≈ `5–6px` visible idle wave on `116px` desktop / `4px` on `82px` mobile, plus stronger drag lag) and synchronous `img.complete` readiness check.

### Instant Move-Grade Badge Timing Fix
- Play Chesper now evaluates player moves at fast depth `9` and immediately renders the spooky move-grade badge + `vsfeed` tag the instant your move is graded (before Chesper thinks, flies over, or replies).
- Your badge stays **steady** on your destination square through Chesper's reply move and redraws, clearing/moving only on your next move, new game, takeback, or replay step.

### Chesper Elo Evolution System (4-Pass Refined)
- **Evolved bodies:** Chesper actually grows up as your Elo rises. **Baby** (0–799) is the original 15-expression sprite set with a frost halo; **Squire** (800–1199) is a taller teen; **Knight** (1200–1599) is a broad, muscular adult with frost wisps off his shoulders; **Elder** (1600+) is a huge old Chesper with a long cloud beard and starlight inside him. Evolved stages are single-pose 256×256 WebP sprites embedded in `index.html`.
- **Pass 2 — Stage physics & motion personality:** Each tier scales glide frequency, horizontal figure-8 width, bob height, squash/stretch elasticity, tail wave speed, and dual-harmonic ripple (`Elder` glides wide and regal; `Baby` hops briskly). 
- **Pass 3 — Progression UX & preview:** **Chesper Evolution** in **Board and sound** settings shows a stage mini-icon, **Elo progress bar** to the next tier, current vs. peak Elo, `+X today` gain badge, `Auto / Baby / Squire / Knight / Elder` live preview buttons, smooth cross-stage morph spring, and a **Test Level-Up** button.
- **Pass 4 — Audit & polish:** Light mode contrast styles, Elder `1.16×` viewport top-margin safety clamp, full `prefers-reduced-motion` static fallback, and anti-tilt `peakElo` locking.


### Fluid Ghost Motion
- Per-pixel ghost warp: the solid core (face, chest, hat) stays still while the thin cloud wisps on his shoulders, arms and edges ripple and flow, and his tail streams with a traveling wave.
- A faint blurred afterimage trails him while he moves, and his translucency gently shimmers. Celebration twirls are a sideways pirouette (no upside-down flips). `prefers-reduced-motion` draws him still.

### Age-Based Voice & Movement
- Each stage plays the same Gentle voice clips at its own pitch and pace (Baby higher and quicker, Knight lower, Elder lowest and slowest), switching as soon as the stage changes in Settings.
- Movement by age: Baby zips all over the screen, Squire is lively, Knight moves steadily, Elder drifts slowly and mostly stays put. Wisps billow outward more strongly on the older, bigger forms.

### First Visit, Emotions & Carrying
- **Grave intro:** first-time visitors see Chesper's grave under a moonlit sky. Tap it and he rises, thanks you for waking him, offers to coach you, then asks for your chess.com username or whether it's your first time. Shown once (`ct:cgIntroDone`); add `?intro=1` to replay it.
- **Emotion sprites per age:** Squire, Knight and Elder each have cheer, sad, shocked and thinking sprites (Gemini-drawn) that swap in with his reactions.
- **Carrying by age:** Baby drags pieces along behind him, Squire carries them in front, Knight hoists them to his chest, and Elder slings them over his shoulder on his back.
- **Personality:** lines use relaxed slang and blunt, tough-love feedback on mistakes, with a tip on what to do better.
