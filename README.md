# Obelisk event upgrade calculator

A single-page calculator (`index.html`) that ranks the event upgrades by % income gain per coin spent, with:

- a shop table (level, next cost, gain, live ETA until affordable, **Bought** button)
- editable assumptions for how each upgrade works (auto catch, spawn rate, golden/rainbow chance and multipliers, bonus spawns)
- a buying plan: the best order for the next N buys, with cost, gain, income multiplier and time for each
- other upgrades and pets that cost snowflakes but don't raise income (attack, resource tap, max health, crit damage, Jingle Bug, Coal Sprite), with logged prices, cost to max, ETAs and how many snowflakes you'll have for them by the event end
- payback times and an event end date: buys that wouldn't pay for themselves before the event ends are left out of the plan
- price formulas per upgrade (level 0 price × 1.4 per level; spawn rate × 1.25), checked against logged prices
- a price history per upgrade that fits linear and multiplier-per-level cost patterns
- Classic, Christmas, Valentine's and Halloween themes, each with its own currency name (Christmas uses snowflakes; the others default to coins and can be renamed in the Currency box, or in the `THEMES` table in `index.html`)

- export/import: copy a JSON backup, paste one back in, or copy a readable results summary (with the backup attached) to share

Open `index.html` in a browser. Data is kept in the browser's localStorage.
