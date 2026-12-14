# Chess today

Type a chess.com username to see the games played today, how many were won, lost or drawn, and the moves where things went wrong. Stockfish runs in your browser to check every move, so nothing is sent anywhere except the public chess.com game lookup.

The whole site is one file, `index.html`. It bundles chess.js (BSD-2), Stockfish 10 asm.js (GPL-3) and the cburnett chess pieces by Colin M.L. Burnett (GPLv2+). Sound effects are generated in the browser, so there are no audio files.

It also shows a rating chart for the last 30 days or 3 months, per time control, from the player's public chess.com games.
