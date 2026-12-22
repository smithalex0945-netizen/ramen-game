# Ramen Rush Tycoon

Long-session idle-arcade ramen restaurant tycoon. One-thumb joystick: carry stacked bowls pot to counter, serve the queue, collect cash, clean dirty tables, stand on pay pads to build. Combo streaks, lunch rush, VIP critics, takeaway riders, staff automation, endless visible upgrades, friends leaderboard revenge loop.

## Layout
- `game/index.html` — current playable build (v3.1, 720x1280, single file, no external assets). Save via `window.hatchWidget` key `ramenSave2` in chat; Snapchat build swaps in Snap storage.
- `snapchat/` — Lens+ Web Lens package source (`index.html` + `snap-api.js`), submission checklist. Zip these two at root for My Lenses.
- `app/` — standalone app (planned, after Snapchat validates): same core, 2 locations, daily quests, named staff, special orders, offline earnings, rewarded ads, no-ads IAP. Supply-chain stock system deferred to a later update.
- `docs/` — design research, incl. Pizza Ready reverse engineering.

## Status (22 Dec 2026)
- v3.1 bot-tested: cleaner at 6:42 optimal, 309 served, unlock gaps 13-37s.
- Lens+ zip chosen for first Snapchat submission (free until expansion paywall). Phone test passed; draft upload pending.
- Art direction locked: cream/terracotta/wood/teal palette, thick outlines, zero emoji, drawn icons. UI must not look AI-generated.
