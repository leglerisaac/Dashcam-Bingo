# Dashcam Bingo

A lightweight, mobile-friendly bingo game for watching dashcam footage. No build tools or backend are required.

## Play
Open `index.html` in any modern browser (the hosted build also uses the identical file in `dist/index.html`).
Tap a square when you see that scenario. Complete any full row, column, or diagonal to win.
New Card shuffles the pool; Reset Marks clears the same card. Your pool and current card are stored locally in your browser.

## Scenario pool
The initial pool contains Isaac's four phrases, enough for a 2×2 card.
Use **Edit squares** inside the game to add your own unique scenarios, one per line.
- 2×2: 4 phrases
- 3×3: 8 phrases and a free center
- 4×4: 16 phrases
- 5×5: 24 phrases and a free center

To change the defaults for all visitors, edit the `DEFAULT_SCENARIOS` array in `index.html`.

Designed for watching recordings; never use while driving.
