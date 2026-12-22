# Ramen Rush Tycoon — Snapchat Web Lens bundle v3.1 (staged, not uploaded)

Built 21 Dec 2026 from Rahul's Gemini v3.1 file (`workspace/user/files/ramen_rush_tycoon_v3_1_9_16.html`).
Nothing has been uploaded or submitted. Rahul's art/pacing verdict on v3.1 and the Lens+ decision below come first.

## Pick ONE zip — this choice cannot be undone later

- `ramen-rush-tycoon-v3.1-lensplus.zip` (32 KB) — includes the `snapchat.subscription` hook.
  Submitting this enrolls the Lens as a **Lens+ Lens** (the earnings route). At the dining-room
  expansion moment the card says "SEE LENS+" and shows Snapchat's upgrade offer to non-subscribers.
- `ramen-rush-tycoon-v3.1-non-lensplus.zip` (32 KB) — no subscription call anywhere in the code.
  **Warning:** per Snap docs checked 21 Dec 2026, a Lens first submitted without Lens+ cannot be
  converted into a Lens+ Lens by a later update. Only pick this if deliberately giving up Lens+ payouts.

Each zip contains only `index.html` (~70 KB, at the root) + `snap-api.js` (@snap/web-lens-api v0.3.0).
Well under Snap's beta limits: zip 8 MB, index.html 1 MB.

## What changed from the v3.1 prototype file

- Persistence swapped from the chat widget bridge to Snapchat account storage
  (`snapchat.storage`, key `save`), debounced, plus on page hide. The game waits for the save to
  load before starting (2.5s timeout so a slow init never blanks it), and never overwrites a
  stored save with a fresh one before loading finishes. Register cash, ready bowls, dirty seats,
  best combo and the offline-earnings timestamp all persist inside the same save.
- Leaderboard: score submitted at startup and on every level-up, encoded `level*100000 + served`,
  so friends get Snapchat's beaten-score notification. Trophy opens Snapchat's native friends
  leaderboard; the simulated friends panel is only a fallback if the native board is unavailable.
- Reset button hidden, hint changed to "DRAG TO MOVE", audio resumes on first touch,
  bot-test hooks removed. Zero emoji, zero localStorage, zero external URLs/fonts in index.html.

## Assets

- `icon-512.png` — new, in the locked v3.1 palette (cream/terracotta/wood/teal/gold, thick ink
  outlines, stacked bowls + coin, no text), centred for the Snapcode circle crop.
- `preview-720x1280.mp4` — 720x1280, 5.0s, H.264 + AAC, 30fps, faststart. Palette-matched
  stylised render; replace with a real phone gameplay capture before submitting if possible,
  Snap wants the preview to match the current build.

## Tested

Node stub test with a fake Snapchat API, both zips: stored save restored (cash/served/builds/
register cash/dirty seat), offline earnings applied (capped 30 min), startup score submitted
(level 5, 123 served -> 500123), periodic save persisted the restored state, trophy opened the
native leaderboard, Lens+ zip called subscription status + upgrade, non-Lens+ zip never touched
subscription. Game loop ran 180 frames with no errors. Not yet tested on a real phone or in Snapchat.

## Before submitting

1. Rahul: play v3.1 and judge art + pacing. Bot took 6:42 optimal to the cleaner (309 served),
   so a human may feel late-game drag; trimming pad costs ~15% is the prepared alternative.
2. Decide Lens+ vs non-Lens+ (above) and confirm Lens+ eligibility basics if going Lens+:
   18+, India eligible, verified phone, monthly quota, public visibility, video first preview, no music.
3. Phone portrait test of the chosen zip contents (serve locally or Snap's preview route):
   HUD safe areas, joystick, trophy, expansion card.
4. My Lenses -> new Lens -> Web Lens -> upload the chosen zip, name "Ramen Rush Tycoon",
   category Game, add icon + preview. Submit only after Rahul approves the exact bundle.
5. Recheck Snap beta limits/docs on submission day; they may change.

Sources checked 21 Dec 2026: developers.snap.com/web-lenses/publishing, /requirements,
/web-lens-api, /release-notes.
