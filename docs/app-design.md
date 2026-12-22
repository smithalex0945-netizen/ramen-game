# Ramen Rush Tycoon — standalone app design (v1)

Gate: build/launch only after Snapchat Lens validates session length and return. Android first (Capacitor wrap of HTML5 core), Google Play $25 one-time, AdMob free, iOS $99/yr after Android revenue.

## v1 scope
- Core loop unchanged from Snapchat v3.1 (combo, rush, VIP, takeaway riders, visible endless upgrades, locked art direction).
- 2 locations: Ramen Shop (current), Beach Stall (ice drinks mechanic, new palette accents). Old shop earns offline.
- Daily quests (3/day), 7-day login rewards.
- Named staff with levels: server/cashier/cleaner, speed + capacity upgrades, Lv badges.
- Special orders: timed bulk orders, lump cash + gems.
- XP level separate from builds; level-up rewards.
- Offline earnings capped (welcome-back popup, 2x via rewarded ad).

## Monetization
- Rewarded ads only at bottleneck moments: 2x offline, instant rush, revive combo, free VIP, instant special-order help. No forced interstitials mid-rush; rare break interstitial after location unlock only.
- No-ads IAP ~Rs299/$2.99, starter pack, gem packs. No gem-gating core progression.
- Target: ad engagement like Pizza Ready's reported 42% via productive frustration, without its ad-density complaints.

## Deferred (post-retention update)
- Supply chain: stock counters (noodles/meat/spring onion), supplier truck, optional garden (plant spring onion/chilli for free stock + freshness tips), premium meat price lever, manager automation. Never hard-block serving: zero stock = plain bowls at lower price.
- Locations 3-4 (Night Market skewers, Kyoto Garden set meals), events, prestige (golden broth multiplier).

## Metrics gate
Median session, % reaching dining expansion/location 2, D1/D7 return, rewarded-ad engagement. If D1 weak, fix loop before adding content.
