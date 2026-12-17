<p align="center"><img src="images/banner.png" alt="Poor or Wealthy" width="100%"></p>

# Poor or Wealthy: Life & Work

A real-time idle business and life simulation for iOS and Android. It is live on both stores in 11 languages.

**[Google Play](https://play.google.com/store/apps/details?id=com.porwe.game)** · **[App Store](https://apps.apple.com/app/id6844397346)** · [Türkçe](README.tr.md)

> This is a **showcase repository**. The game is a commercial product, so its full source code is private. This page describes the
> architecture, the engineering decisions and the measured results. Selected code can be shared with reviewers on request.

<p align="center">
  <img src="images/playstore_en_1_empire.png" width="19%">
  <img src="images/playstore_en_2_career.png" width="19%">
  <img src="images/playstore_en_3_market.png" width="19%">
  <img src="images/playstore_en_4_invest.png" width="19%">
  <img src="images/playstore_en_5_life.png" width="19%">
</p>

## The game in one paragraph

Every player starts unemployed, living in a rented flat. They take a service job, save money and buy businesses, property, cars and
stocks, and the economy runs second by second. Four difficulty modes change starting money, base income, taxes and ad effect. Earnings
keep accumulating while the app is closed, up to a stage-based cap. Revenue comes only from **opt-in rewarded ads** and in-app purchases.
The game never shows an ad on its own; this is a deliberate design principle.

## Facts

| | |
|---|---|
| Platforms | iOS, Android (one codebase) |
| Stack | TypeScript (strict), React Native, Expo / EAS Build |
| Backend | Supabase (auth, leaderboard, purchase webhooks, account deletion, measurement); Postgres migrations |
| Services | AdMob (rewarded), RevenueCat (IAP), Sentry (crash reporting), Google & Apple sign-in |
| Size | ~17,800 lines of TypeScript (tests excluded) |
| Tests | **356 automated tests** in 40 files (Vitest), all passing |
| Save format | Versioned schema (v21) with a migration per version, each tested |
| Languages | 11: tr, en, es, pt, id, th, ar (RTL), de, ja, it, hi |
| Release | Google Play in 178 countries (Dec 2026), App Store (Dec 2026) |

## Architecture

```mermaid
flowchart LR
  subgraph App["React Native app (Expo)"]
    UI["UI screens<br/>(no game rules)"] --> Store["State store"]
    Store -->|"ilerlet(state, seconds, open)"| Engine
    Engine["Game engine<br/>pure functions"] --> Config["Config<br/>(every number from the design doc)"]
    Engine --> RNG["Seeded RNG"]
    Store --> Save["Save / load<br/>versioned schema + migrations"]
  end
  Store --> Ads["Rewarded ads<br/>(preload, retry, ready state)"]
  Store --> IAP["In-app purchases"]
  Store --> Server["Supabase<br/>auth · leaderboard · measurement"]
  Server --> SQL["SQL analysis<br/>retention · ad health · abuse checks"]
```

**Design rules the code follows**

1. **One entry point for the engine.** `ilerlet(state, seconds, isOpen)` takes a state and returns a new one. It never reads the clock;
   time is passed in. The same input always gives the same output.
2. **Offline progress is simulated, not estimated.** When the player returns, the elapsed time is split into steps of at most 60 seconds
   and is also cut at event, cycle and day boundaries. The offline cap is applied at the end.
3. **No magic numbers.** Every number and list in the design document lives in `config/`. Automated tests enforce the other code rules:
   the engine never calls `Date.now`, never imports React, and `Math.random` is not used anywhere.
4. **Deterministic randomness.** All randomness comes from a seeded generator, never from `Math.random`. This makes every rule testable.
5. **The design document is the single source of truth.** When code and document disagree, the document wins. Each document version
   lists which settings, code and tests it affects.

## Engineering results (measured)

### 1. Economy balance validated against a reference model
The design document comes with an independent **Python reference model** of the economy. A simulated player ("bot") runs the real engine
and must reach each milestone within **±15%** of the reference model's time. This is an automated test, so a balance regression breaks the
build.

### 2. Rewarded-ad failures: from 41 a day to 0
In production, some players pressed the ad button and nothing happened. Server-side measurement logged each failure and its error code.
The fix was to preload ads, retry with back-off, refresh stale ads, and show a "preparing" state instead of a dead button.

| Version | Ads watched (24 h) | Failed loads (24 h) |
|---|---|---|
| 1.1.0 (before) | 219 | **41** |
| 1.3.0 (after) | 102 | **0** |

*Measured on the live player base, December 2026.*

### 3. Abuse detection from our own data
A daily SQL check ranks accounts by their share of daily ad views and the time between views. One account was producing **~20% of all
daily ad views**, many less than a minute apart. Ad networks can treat this as invalid traffic, which puts the whole account at risk.
Version 1.3.0 added a per-button cooldown. The finding also led to a studio-wide rule that every game ships with a **forced-update
mechanism** from its first release, because older versions cannot be fixed once they are out.

### 4. Paid acquisition experiment
Two small install campaigns (Indonesia and Brazil, ~740 installs) tested whether paid users pay back through ad revenue.

- Cheaper installs were **not** better. The cheaper market had fewer players who opened the game and lower ad prices. Per unit spent,
  it returned less than half of the more expensive market.
- Day-1 retention was about 30% and day-3 about 12% (small sample, a few hundred players).
- The conclusion: grow revenue per player before spending on acquisition.

## How it was built

The game was built by a solo developer working with an **AI coding agent (Claude Code)**. The work was split as follows:

- **Developer:** wrote the game design document and acceptance criteria, made every product and balance decision, tested on real devices,
  ran the store releases and analysed live data.
- **AI agent:** implemented the code under written rules: strict TypeScript, a pure engine, no hard-coded numbers, a test for every rule,
  and versioned saves with migrations. It worked one milestone at a time, and each milestone needed the developer's approval.

The interesting part is the process. A detailed specification, automated acceptance tests and live measurement made it possible to
ship and maintain a commercial game this way.

## Contact

FlyWorks Games · [flyworksgames.pages.dev](https://flyworksgames.pages.dev)
