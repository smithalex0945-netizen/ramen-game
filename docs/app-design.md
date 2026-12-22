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

## Benchmarks and kill gates (Gemini research, 22 Dec 2026)
- Mobile median D1 ~22%, top quartile >30%; session median 3.1-3.5 min, top quartile ~5.2 min. Our Snapchat target 4+ min median is top-quartile territory.
- India hyper-casual: CPI Rs6-15, D1 25-35%; kill/pivot if D1 <30% or CPI >Rs15 in first 5,000 installs. Hybrid: CPI Rs20-50, D1 35-45%.
- Unit rule: D30/D90 LTV > CPI. Every extra 60s session and rewarded video matters.
- QA on sub-2GB RAM Android; crashes/stutter destroy D1.

## Ad architecture
- Zero forced interstitials in onboarding; later only at natural breaks (location complete, offline claim return, rush end), never mid-rush.
- Rewarded placements ranked: 2x offline, instant rush, speed/tray buff, top-off cash bag within 15-30% of next pad, combo revive, instant extra helper.
- A/B guardrail: ARPDAU up, retention drop <=1pp, 7-14 day cohorts by geo/device.
- Mediation (AppLovin MAX/LevelPlay) + attribution (Tenjin/Adjust), pre-cache rewarded ads.

## UA creative
- Design for 6-second hook; test satisfaction loop, near-miss frustration, before/after evolution. Track IPM and deep events, not installs. Creative fatigue ~7 days.

## Telemetry (before any UA spend)
FTUE funnel, economy/friction events, monetization events per placement. See research note in chat 22 Dec 2026.
Prototype status (22 Dec 2026): app/index.html has mock rewarded placements (top-off cash bag at 15-30% shortfall, combo revive at 10+, instant rush; all MOCK 3s, opt-in, cooldowns persisted in save) plus an in-memory telemetry stub (window.__ramenEvents, console.debug, no network) covering the FTUE funnel, upgrade/rush/combo/offline/quest/special-order and per-placement rv events. Real SDK/mediation/attribution still to wire at Capacitor stage.
