# Crypto monitoring system - build spec

Source: the owner's written brief, 2026-11-28 ("Crypto AI trading strategy -
monitoring & risk parameters"). Sections 1-8 below are the brief, kept in his
wording. The "Build" section after it is how to turn it into code in this repo.

This spec **takes priority over `docs/PLAN.md`** where they differ. In particular
it is monitoring and simulation only (section 8). `PLAN.md`'s altcoin trading
steps are on hold until the owner authorizes trading.

---

## The brief

**Objective:** an AI monitoring system that identifies speculative cryptocurrency
opportunities, optimizes CAD-to-crypto purchasing routes, detects unusual market
activity, and enforces strict liquidity and risk controls before any investment
decision.

### 1. Currency conversion optimization
- Monitor CAD/USD exchange rates.
- Compare buying crypto directly with CAD against converting CAD into USD, USDC
  or USDT first.
- Calculate the total cost of each route: spreads, conversion fees, trading fees,
  transfer costs.
- Identify which route delivers the most crypto for the same starting CAD.
- Monitor favourable exchange-rate moves separately from crypto price moves.

### 2. Market monitoring
- Track prices, dips, rallies and trading volume.
- 24-hour, 7-day and 30-day performance.
- Flag unusual volume increases and possible momentum changes.
- Compare prices across supported exchanges for arbitrage **after all costs**.
- Separate genuine opportunities from hype, manipulation and pump-and-dumps.

### 3. Speculative watchlist
- Start with **Midnight (NIGHT)**, **Jupiter (JUP)**, **THORChain (RUNE)**.
- Research lower-market-cap coins with credible projects, enough liquidity and
  possible long-term growth. A low token price alone does not mean undervalued.

### 4. Budget - bucket system
- A separate maximum budget per coin (example: Bitcoin bucket = $500 CAD).
- Split purchases into smaller allocations at different price levels.
- Never exceed a bucket's budget.
- Track CAD, USD, USDC and USDT balances separately.
- Never assume a dip automatically justifies buying.

### 5. Liquidity and security rules
- Check volume, order-book depth, bid-ask spread and estimated slippage.
- Decentralized tokens: is liquidity locked, for how long, can it be withdrawn?
- Flag concentrated ownership, unlocked liquidity, suspicious contracts and
  honeypot risk.
- Check that tokens can actually be sold.
- Enforce maximum exposure, loss limits and minimum liquidity.
- A liquidity lock does not guarantee safety.

### 6. Exchange comparison
- Evaluate KOHO and other Canadian platforms available to the owner.
- Verify per platform: supported coins, trading pairs, deposit methods, fees,
  spreads, withdrawal costs, API capabilities.
- Verify KOHO's advertised 0.5% fee; do not assume it is the full cost.
- Compare effective execution cost against Crypto.com and other eligible
  exchanges.
- Do not assume every platform supports USDT or USDC.

### 7. Report for each opportunity
- Name and ticker
- Current price and quote currency
- Recent price moves
- Market cap and liquidity
- Risk indicators
- Cheapest purchase route from CAD
- Estimated crypto received after all costs
- Verdict: **monitor**, **investigate further**, or **flag for human review**

### 8. Execution restrictions
Monitoring and simulation only. **Do not execute trades, connect funded trading
permissions, or transfer funds without explicit human authorization.**

---

## Build

### Ground rules for the builder
- No order, transfer or withdrawal code in the new modules. Use public market-data
  endpoints only; no API keys are needed for any step below.
- Every number in a report carries its source and timestamp. Anything that could not
  be fetched or verified is shown as **unverified**, never filled in from memory.
- Platform facts (fees, supported coins, USDT/USDC availability, API) are researched
  from the platform's own pages and dated. Note when a platform publishes no
  fee schedule (KOHO's spread, for example, may only be visible at checkout).
- The verdict is one of the three words in section 7. Never "buy".
- Each step lands with tests (fixture data, no network in tests) and `pytest` green.

### Steps

1. **Config: buckets and watchlist.** New `[monitor]` section in
   `config.example.toml`: watchlist (`BTC`, `NIGHT`, `JUP`, `RUNE`), per-coin
   bucket budget in CAD and number of tranches with price levels, minimum 24h
   volume, maximum spread, maximum slippage at the planned order size, maximum
   loss per bucket. Simulated balances held separately in CAD, USD, USDC, USDT.

2. **Market data** (`btc_agent/market.py`). Via ccxt public endpoints: ticker,
   order book and daily candles per coin per exchange. Market cap and supply from a
   public aggregator (CoinGecko free API). CAD/USD rate from the Bank of Canada
   Valet API (official daily rate) plus each exchange's own USDT/CAD or USDC/CAD
   book. Handle a coin not being listed on an exchange as normal, not an error.

3. **Route optimizer** (`btc_agent/routes.py`). For a CAD amount and target coin,
   enumerate routes available on each platform: CAD->coin, CAD->USDT->coin,
   CAD->USDC->coin, CAD->USD->coin. Walk the real order book at that size for each
   leg, apply that platform's fees, add any transfer cost between platforms. Output
   coin received per route, cost in CAD and in %, and the winner. Separately report
   how today's CAD/USD compares with its 30-day range (section 1, last bullet).
   CLI: `btc-agent route --coin BTC --cad 100`.

4. **Signals and manipulation flags** (`btc_agent/monitor.py`). 24h/7d/30d change,
   dip and rally detection, volume vs 30-day median (flag above e.g. 3x), momentum
   change. Pump-and-dump flags: price spike with volume spike on one venue only,
   thin order book, spike followed by fast reversal, large price gaps between
   exchanges. Cross-exchange arbitrage only reported if the gap survives fees,
   spread, slippage and withdrawal cost.

5. **Liquidity and security checks** (`btc_agent/risk.py`). CEX: depth within 1-2%
   of mid, spread, slippage at the bucket's tranche size. DEX tokens: holder
   concentration, liquidity lock and duration, contract and honeypot checks
   (for example GoPlus or the chain's explorer), whether a test sell is possible
   (simulated only). Each check returns pass / fail / unverified with its source.
   A failed liquidity minimum forces the verdict to at most "monitor".

6. **Exchange comparison** (`docs/EXCHANGES.md` plus `exchanges.toml`). One entry
   per platform: KOHO, Crypto.com, and the Canadian registered platforms the
   owner can use (for example Kraken, Wealthsimple, Coinbase, Bitbuy, Newton,
   Shakepay - confirm which are eligible). Fields from section 6, each with source
   URL and date checked. The route optimizer reads fees from `exchanges.toml`.
   Platforms with no API are compared on their published costs only, and say so.

7. **Report** (`btc-agent scan`). For each watchlist coin and any researched
   lower-cap candidates, print the section 7 fields as a table and write the full
   evidence to `reports/YYYY-MM-DD.md` (gitignored). Candidate research lists why a
   coin is included (project, liquidity, listings, token unlocks, activity) with
   sources, and why a low unit price is not a reason.

8. **Simulation.** Extend paper mode to the bucket system: tranche plan per coin,
   simulated fills on the cheapest route, multi-currency balances, loss limit that
   stops a bucket. It never buys just because of a dip; a tranche fires only on
   its configured rule. Backtest each rule with costs before it is used, per
   `CLAUDE.md`.

### Done when
- `btc-agent scan` produces the section 7 report for BTC, NIGHT, JUP, RUNE using
  live public data, with every figure sourced or marked unverified.
- `btc-agent route` shows each available CAD route's real cost for a given amount.
- `docs/EXCHANGES.md` answers every section 6 question for each platform, dated,
  including what KOHO's 0.5% does and does not cover.
- No code path in the repo can place a real order without the existing live-mode
  opt-in, and the new modules have no trading code at all.

### Known unknowns (verify, don't assume)
- Which of NIGHT, JUP and RUNE are listed on which Canadian platforms, and in
  which pairs. Small or new tokens are often not on registered Canadian platforms.
- Whether USDT can be bought on any platform the owner uses; Canadian rules have
  restricted some stablecoins. USDC may be the only option, or neither.
- Whether KOHO offers any API. If not, it can only be compared, not monitored live.
- NIGHT is a recent token; its supply, unlock schedule and liquidity need checking
  from primary sources before any report treats it as established.
