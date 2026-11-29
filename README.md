# Adventures of Deborah — hosting package

This is a static HTML game prepared for HTTPS hosting (for example, GitHub Pages).

## Files
- `index.html` — the game
- `manifest.json` — installable web-app metadata
- `sw.js` — offline app-shell caching
- `icon.svg` and `apple-touch-icon.png` — app icons

## Important checks before sharing
1. Host the contents of this folder on an HTTPS static host.
2. Open the hosted link in Safari on the iPhone.
3. Add it to the Home Screen from Safari's Share menu.
4. Open it from the new Home Screen icon and test progress saving.
5. Keep using that same Home Screen app/browser context; local progress is stored on that device.

## Known game-logic issue to resolve
The current source code sets `save.unlocked = 24` and renders all 24 map nodes as playable. It does save completed levels and collected keys in `localStorage`, and completed levels can be replayed, but the current code does **not** enforce date-based level unlocking. This should be fixed and tested before the Advent game is shared.
