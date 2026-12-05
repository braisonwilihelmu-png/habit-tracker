# Habit Tracker

A small offline-capable habit tracker. Plain HTML, CSS and JavaScript, no build step. Data stays in your browser (localStorage).


## Use it on your phone
- **Android (Chrome):** open the link, tap the menu, then **Add to Home screen** (or **Install app**).
- **iPhone (Safari):** open the link, tap Share, then **Add to Home Screen**.

## Notes
- Data lives on each device separately. Use **Export backup** and **Import backup** to move it between devices or keep a copy.
- After you change the code, bump `CACHE` in `sw.js` (for example `habits-v2`) so phones pick up the update.
