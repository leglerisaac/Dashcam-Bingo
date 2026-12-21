# Dashcam Bingo

A lightweight, mobile-friendly bingo game for watching dashcam footage, mechanic compilations, and bodycam recordings. No build tools or backend are required.

## Play
Open `index.html` in any modern browser (no server is needed).
Tap a square when you see that scenario. Complete any full row, column, or diagonal to win.
New Card shuffles the pool; Reset Marks clears the same card. Your pool and current card are stored locally in your browser.

## Game modes
Switch between **Dashcam Bingo**, **Customer States Bingo**, and **Bodycam Bingo**. Each mode keeps its own phrases, card, and progress in the browser. Customer States starts with 40 editable mechanic-compilation scenarios. Bodycam starts with a blank phrase pool; add at least four scenarios for a 2×2 card, or save a partial list and add to it later.

## Scenario pool
The Dashcam pool contains Isaac's 42 phrases. Customer States has 40 starter phrases. Bodycam unlocks classic 5×5 bingo after 24 phrases are added. All modes support a free center space on odd-sized cards.
Use **Edit squares** inside the game to add your own unique scenarios, one per line.
- 2×2: 4 phrases
- 3×3: 8 phrases and a free center
- 4×4: 16 phrases
- 5×5: 24 phrases and a free center

To change the defaults for all visitors, edit the `DEFAULT_SCENARIOS`, `DEFAULT_CUSTOMER_SCENARIOS`, or `DEFAULT_BODYCAM_SCENARIOS` array in `index.html`.

Designed for watching recordings; never use while driving.
