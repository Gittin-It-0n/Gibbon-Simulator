GIBBON SIMULATOR — README
=========================

Copyright (c) 2026 Jonathan Wright
Licensed under the MIT License (see LICENSE.txt).

1. OVERVIEW
-----------
Gibbon Simulator is a mobile-first 8/16-bit arcade game built in a single
self-contained HTML5 file (`gibbon_simulator.html`). You play as a Southeast
Asian gibbon—the fastest non-flying arboreal mammal—racing through the canopy,
snatching tropical fruits from rival monkeys, pulling an adolescent tiger's
tail at the base of the tree for a score multiplier, and reaching the orangutan
sanctuary at the end of the level.

2. HOW TO PLAY
--------------
Open `gibbon_simulator.html` in any modern mobile or desktop web browser
(Chrome, Safari, Firefox, Edge).

Controls:
- Mobile / Touch: Use the on-screen D-Pad to move/climb and tap the gold
  `SNATCH / GRAB` button for actions.
- Desktop / Keyboard: Use Arrow Keys or `WASD` to move/climb, and `Space` or
  `Enter` for `SNATCH / GRAB`.

Stages:
1) Canopy Chase (Top-Down Vertical Scroll):
   - Swing across vines and branches to get a brachiation speed boost.
   - Collect wild Southeast Asian tropical fruits by rarity:
     * Wild Fig (Common): 10 pts
     * Rambutan (Uncommon): 25 pts
     * Mangosteen (Rare): 50 pts
     * Durian (Ultra-Rare): 100 pts
   - Press `SNATCH / GRAB` to dash through rival monkeys and steal their
     carried fruit before they bump you.
2) Tiger's Tail Challenge (Static Side View):
   - Climb down the vine ladders behind the patrolling adolescent tiger.
   - When `GRAB!` appears near the tiger's tail tip, press `SNATCH / GRAB`
     and immediately climb back up to the upper canopy before the tiger turns.
   - Each successful Grab & Escape boosts your Currency Multiplier (+0.5x,
     up to x3.0). Once you have at least 1 grab, take the `ESCAPE>` vine on
     the top-right (or complete 3 grabs) to advance.
3) Orangutan Sanctuary (End-of-Level Cutscene):
   - Play with the baby orangutan while Mother Orangutan reads her book—until
     she notices the camera, hides the book, and starts aping around!

3. CHROME PERSISTENCE NOTE (COOKIES VS. LOCALSTORAGE)
-----------------------------------------------------
If you open `gibbon_simulator.html` directly via `file://`, Google Chrome
blocks `document.cookie` for security reasons. To ensure your High Score,
Best Multiplier, and Loops Cleared persist reliably across sessions, the game
uses `localStorage` as its primary storage with an automatic `document.cookie`
fallback when served over HTTP/HTTPS.
