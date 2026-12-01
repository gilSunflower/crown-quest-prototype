# Crown Quest — Welcome Quest prototype

Animated HTML prototype of the Starter / Welcome Quest screen, built from the Figma
"Starter Quest — Hand-off" (CCC New Design).

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 5317
```

Then go to http://localhost:5317.

## Panels

- **States** (left): set each quest to 0 (as designed) or 1 (completed) to play the Quest complete flow,
  "Complete all" to run them all, and jump to the Grand reward claim screen.
- **Controls** (right): sliders for every animation (sign swing, bulbs, intro, character, quest complete,
  Grand reward claim, coin burst, tooltip). **Save** (or ⌘S) keeps your values in this browser;
  **Copy** copies them as JSON; **Reset** goes back to the defaults.

Keys: `R` replays the intro, `1` / `2` switch screens.

## Files

- `index.html` — the whole prototype (HTML, CSS, JS in one file). Slider defaults are in the `CONTROLS` list.
- `assets/` — images and SVGs exported from Figma; `assets/claim/` holds the Grand reward screen art.
