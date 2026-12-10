# mhwilds-editor

**Open the editor:** 
https://aliend2.github.io/mhwilds-editor/
Or from Deployment.
Works in any browser, including phone browsers.

Please always make a backup of your original save before editing.

Editor only loads Gogma-Artian weapons and non fixed charms

## How to use
1. Open your `data001Slot.bin` (compressed or already decompressed — both work).
2. Make your edits.
3. Click **Download edited save** — it's re-compressed so the PS5 can read it.
4. Put it back on your PS5.

## Features
- **Gogma Artian weapons** — set bonus + group skill, element, and reinforcements.
- **Charms** — skills and decoration slots.
- **Max all** — sets every item to 9999 and adds the items from my inventory (pretty much every item in the game).
- **Artian Parts** — adds every Artian part and sets them all to 9999.
- **Download decompressed copy** — the same save, decompressed, (WITH YOU'R EDITS), for hex editing. The PS5 can't read this one; load it back into the editor and use **Download edited save** when you're done.

## Weapon reinforcement rules
- Up to **7** bonuses (not 5).
- Slot **1** will not show in-game but still counts. slot 7 is greyed out until slot 6 is filled.
- Never use the same bonus **3 or more times** — the game wipes all reinforcements. Max 2 of each, e.g. 2× Attack EX, 2× Attack III, 1× Affinity EX, 1× Attack II, 1× Sharpness/Ammo EX,.
- 7 is the limit because all bonuses are packed into one 64-bit (20-digit) number. With 7 bonuses the first one must be 18 or lower; the editor warns you if it doesn't fit.

## Charm rules
Keep charms legal — the game wipes anything impossible. Tip: add a dozen charms with different skills and slots and see which ones survive.


## Credits
Thanks to **kvasszn** for [ree-save-editor](https://github.com/kvasszn/ree-save-editor) —
`assets/mhwilds` files.
