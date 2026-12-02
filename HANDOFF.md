# Crown Quest — Welcome Quest prototype: handoff

Where things stand so you can pick up from here.

## Open it

Unzip and double-click `index.html` (Chrome recommended). Nothing to install; the only thing loaded from
the internet is the Outfit font from Google Fonts. If a browser blocks local files, serve the folder instead:

```bash
python3 -m http.server 5317
```

and open http://localhost:5317.

## Source design (Figma)

File: **CCC New Design** (`Demvg0ShwXqXnzPiAekC3N`), section "01 · Quest screen — latest".

| What | Node |
|---|---|
| Quest screen, 7 missions, 2 prizes (main screen of the prototype) | `25025:34448` |
| Quest header · Grand reward (the WELCOME QUEST sign) | `25479:32052` |
| Grand reward claim screen (the one the prototype follows) | `25502:137068` |
| Character on the quest screen ("Elegant woman holding two purple tickets") | `25464:120512` |
| Character on the claim screen ("Auburn heroine peeks with purple tickets") | `25502:137403` |

Note: the claim frame's button says ACCEPT; the prototype keeps **CLAIM** on purpose.

## How to use it

- **States panel (left):** set each quest to 0 (as designed) or 1 (completed). Switching to 1 plays the
  quest-complete flow. **Complete all** runs them one after another (Overlap stagger sets the gap).
  **Grand reward** jumps straight to the claim transition. **Reset** puts the quests back.
- **Controls panel (right):** a slider for every animation, grouped as Grand Reward swing, Sign bulbs,
  Intro, Character, Quest complete, Grand Reward claim, Coin burst, Tooltip.
  - **Save** (or ⌘S) keeps your values in this browser only. A pink dot means unsaved changes.
  - **Copy** copies all values as JSON. Paste them over the `def:` values in `CONTROLS` to make them
    the file's defaults for everyone.
  - **Reset** goes back to the defaults (press Save to keep).
- Keys: `R` replays the intro, `1` / `2` switch screens.

## What's animated

**Intro (quest screen):** sign drops in and the hanging Grand Reward board swings from its rings
(damped-pendulum easing), marquee bulbs chase, tickets scale in with a stagger. The character rises
from behind the first quest ticket with an elastic bounce, then breathes: width and height scale in a
loop, with height running a little behind width.

**Quest complete:** the ticket's bar fills (a clip reveal, so nothing pink shows before it starts), the
count ticks up, the ticket flips to Completed, then the next Grand reward progress point fills left to
right. Points fill one after another, never at the same time.

**Grand reward claim (after the last quest):**
1. The character sinks back behind the tickets. The tickets only leave once she's fully hidden.
2. Tickets leave bottom-up, then the sign, timer and close button.
3. Claim screen: rays glow pops in with a bounce and spins; the WELCOME QUEST sign bounces in with the
   peeking character attached to it; GRAND REWARD title, then the two rewards (2.5M coins, 1,000 SC)
   pop in; CLAIM button.
4. Coin burst from the rewards in all directions. Coins fade out before they reach the screen edge.
   Pressing CLAIM fires the burst again.

All motion follows the team rule: as few keyframes as possible (usually two poses), shaped with easing
curves (cubic, back, elastic, damped pendulum).

## Code map (`index.html`, one file)

- **CSS** at the top: `:root` holds the animation variables the sliders write to (`--swing-*`, `--bulb-*`,
  `--hero-*`, `--breathe-*`, easing curves `--ease-elastic`, `--ease-swing`).
- **`HEADERS`**: per-sign data (box size, marquee image, title SVG, swing pivot, bulb positions in 2000×667
  reference coordinates, prizes). `h2` is the 2-prize WELCOME QUEST sign; `h3` the 3-prize variant.
- **`SCREENS`**: the screens you switch with `1` / `2` (`main-2`, `main-3`).
- **`CONTROLS`**: every slider (`id`, label, range, `def`). `applyKnobs()` pushes values into CSS variables;
  ids in `LIVE` change without replaying the intro.
- **`flowComplete()`**: the quest-complete sequence. **`fillSeg()`**: one Grand reward point filling.
- **`flowClaim()`**: the transition to the claim screen. **`renderClaim()`**: claim screen markup.
  **`burstCoins()`**: the coin burst (generated coins; all settings come from the Coin burst sliders).

## Assets

- `assets/` — Figma exports for the quest screen (marquee, titles, tickets, icons, prizes, lobby background,
  `character.png`).
- `assets/claim/` — claim screen art (rays, marquee, title, coin images, `character-peek.png`).

## Open items / ideas

- The character has only the reveal, breathing and hide; no idle gestures yet.
- The slider defaults in the file are the original ones; the tuned values from the last review session
  aren't baked in yet (see Copy above).
- Only the 2-prize screen got the new sign design; the 3-prize screen (`main-3`) still uses the older one.

Repo (same files): https://github.com/gilSunflower/crown-quest-prototype
