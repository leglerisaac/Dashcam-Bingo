# Dashcam Bingo

A lightweight, mobile-friendly bingo game for watching dashcam footage and mechanic compilations. No build tools or backend are required.

## Play
Open `index.html` in any modern browser (no server is needed).
Tap a square when you see that scenario. Complete any full row, column, or diagonal to win.
New Card shuffles the pool; Reset Marks clears the same card. Your pool and current card are stored locally in your browser.

## Game modes
Switch between **Dashcam Bingo** and **Customer States Bingo**. Each mode keeps its own phrases, card, and progress in the browser. Customer States begins with an empty user-authored scenario pool: add at least four phrases to create a playable card. You can save a partial list and add to it later.

## Scenario pool
The Dashcam pool contains Isaac's 29 phrases, enough for classic 5×5 bingo with a free space. Five extra phrases allow the game to vary between cards.
Use **Edit squares** inside the game to add your own unique scenarios, one per line.
- 2×2: 4 phrases
- 3×3: 8 phrases and a free center
- 4×4: 16 phrases
- 5×5: 24 phrases and a free center

To change the defaults for all visitors, edit the `DEFAULT_SCENARIOS` or `DEFAULT_CUSTOMER_SCENARIOS` array in `index.html`.

Designed for watching recordings; never use while driving.
