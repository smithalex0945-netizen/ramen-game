# Pizza Ready reverse engineering (21 Dec 2026)

Sources: public gameplay recordings/descriptions, guides, industry analyses (Gamigion), store listings. Pizza Ready is a proprietary Unity game; its source code is not public and was not decompiled. Code-level notes below are inferred architecture from observed behaviour, the standard way these games are built.

## Scale
- Supercent, released Jul 2023. 221M downloads reported (Gamigion, ~2024); AppRadar estimates ~415M installs, ~174k/day, ~$706k/month revenue (Dec 2026 estimate, treat as rough).
- IAP revenue per download ~$0.11 Tier-1, <$0.05 global; ads are the real money. US ARPU ~$0.29. Ad engagement rate reported 42% vs casual genre 25-30%.
- Audience ~63% female. Non-competitive, cosy, inclusive theme.

## Core loop (observed)
1. No menu, no tutorial wall. Player spawns in shop, objective line tells next action ("Move to pizza counter", "Sell pizza", "Collect sales", "Unlock new area").
2. Stations are automatic: stand at oven, pizzas stack onto your back; stand at counter, stack transfers, customers pay, cash stacks appear; walk over cash to collect onto your back; stand on buy pad, cash pours out until paid, object builds.
3. Player is the bottleneck, not the oven. Every upgrade removes a job from the player's feet: first staff mans counter, next transports oven->counter, then cleaning.
4. Dual channel: counter dine-in (sit, eat, dirty table, clean) + drive-thru cars (no seating, pure throughput). Two queues competing for one inventory and one player.
5. Zones: dining room expands in priced zones (e.g. NEW ZONE 400, tables 250); HR room and upgrade office are physical rooms you walk into; new locations (burger shop etc.) on a world map, old shops keep earning offline.

## Progression systems (layered, this is the depth)
- XP level separate from builds: serving/objectives grant XP (bar like 39/60), level-up screen grants cash+gems, unlocks zones/features, offers double reward for ad/gems.
- Objectives chain: one clear next task at all times, each pays XP/cash.
- Special orders: timed bulk orders (deliver 21 drinks / 25 pizzas) paying lump cash+gems. Creates urgency spikes inside steady loop.
- Named staff (Dough, Cheese, Sauce, Pineapple, Bulgogi) hired/upgraded in HR room: level, speed, capacity. Named = attachment, visible level = progress.
- Machine/counter/table/drive-thru/merge-line upgrades with % efficiency labels (180%, MAX). Every upgrade shows a number and a visual tier.
- Merge line: later production chain where items combine (pizza + drink) for higher value.
- Meta: Pizza Diary daily quests, Cheese Road event track, daily gift, seasonal events (Food Festival leaderboard), skins, gems premium currency, premium pass/bundles, no-ads IAP.
- Offline earnings capped: business earns while away but caps, creating return trigger.

## Monetization psychology
- Productive frustration: bottleneck -> queue anger -> game offers relief at peak annoyance (ad boost, staff, currency). Ads feel like bailout, not interruption. 42% engagement.
- But overdone: top complaint is ad density (forced ads every ~30s in later versions), progression gated behind ads/gems. Retention suffers; reviews complain.
- Lesson: rewarded opt-in at bottleneck moments yes; forced interstitials mid-flow no (Snapchat: Lens+ gate at expansion; standalone: rewarded only + rare break interstitial).

## Inferred code architecture
- Entity state machines: Customer (enter, queue, order, pay, sit, eat, leave / angry-leave), Staff (idle, fetch, deliver, clean, collect), Car (queue, order, pay, exit), Station (producing timer, output stack), Pad (locked, paying partial, built).
- Inventory as physical stacks with carry capacity; transfer rates when actor in radius of station; cash as physical stack entities, not just a number.
- Spawn director: interval scales with capacity/upgrades, queue caps per channel, patience timers with mood faces.
- Pathfinding: navmesh in Unity, staff job assignment by priority queue; known failure mode staff blocking each other at counter.
- Economy tables: pad costs, upgrade % per level, XP curve, special order sizes/rewards, offline rate+cap, ad offer triggers on bottleneck detection.
- Save: persistent shop state, staff levels, currencies, timestamps for offline/events.

## What Ramen Rush already has
Bounded shop, auto stations, stack carry, pay pads with partial payment, queue/seat/eat/dirty/clean, dual channel (counter + takeaway riders), 3 staff roles, objective line, level=builds with bonus, endless upgrades, leaderboard revenge loop (Snapchat-specific, Pizza Ready has none of this social layer).

## Gaps worth stealing (priority)
1. Visible upgrade tiers + % labels on every endless upgrade (Rahul flagged: paying after level 20 changes nothing visually).
2. Special orders: timed bulk order (e.g. office order 15 bowls in 60s) for lump cash. Urgency spike, fits rush/combo.
3. Named staff with levels (server/cashier/cleaner get names + Lv badges, upgrade in place).
4. XP separate from builds only for standalone app; Snapchat keep level=builds (leaderboard clarity).
5. Merge/combo item: ramen+drink tray order paying premium once drinks built.
6. Daily quest/diary + event track: standalone app only.
7. Offline earnings capped with welcome-back: standalone; Snapchat light version if storage timestamp allows.

## What not to copy
Forced ad density, gem-gating core progression, toilet cleaning chores, menu/tutorial friction, pay-to-progress walls. Theme, art, layout, name stay original.
