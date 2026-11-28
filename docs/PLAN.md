# Plan to implement: split-bucket crypto agent

Source: text messages from Joe (the owner's partner), 2026-11. This file restates
them so a Claude Code session can build from it. Where the messages were unclear,
the reading used here is marked **(interpretation)** and listed under open questions.

## The plan, as Joe described it

Starting money: **$1,000**, split into two buckets that are **kept separate**.

### Bucket A - Bitcoin, $500

1. Do not buy all at once. First buy is **20% of the bucket = $100**.
2. The other **$400** is held back and used for BTC as the price moves up or down,
   with the aim of lowering the average cost of the BTC bought. **(interpretation:
   staged buys on dips; see open question 1)**
3. If the $400 cannot improve the average cost, it may be used for quick trades on
   other cryptos to raise more capital for BTC. **(interpretation; see open question 2)**

### Bucket B - other crypto, $500

1. The AI researches which cryptos are likely to still matter in the next **3-9
   months** and which are likely to become irrelevant.
2. Quick trades on those coins, using market volatility, to generate more capital
   that goes into BTC.

### Cheapest route into BTC

Fees matter on every exchange, purchase and trade. Before each BTC buy, compare:

- **Direct:** CAD -> BTC.
- **Via USDT:** CAD -> USDT -> BTC (USDT stands in for US dollars, so no CAD->USD
  bank conversion).

Take whichever gives more BTC after all fees and spreads. Example from Joe: if BTC is
59k USD, price the same buy in CAD and check it against the exchange rate.

### What Joe wants from the AI

More than "I can't predict the future": researched hard facts about up-and-coming
cryptos that the two of them can act on.

## What exists today vs. what this needs

| Plan item | Today | To build |
|---|---|---|
| Staged BTC buys (A1, A2) | Only a trend rule that is fully in or out | A staged-entry strategy: first tranche, then further tranches on rules |
| Separate buckets | One account, one asset | Per-bucket balances, caps, journal and ledger; no money moves between buckets except realised profit from B into A |
| Route comparison | One symbol (`BTC/USD`) | Quote both routes from live order books incl. fees, pick the cheaper, log both numbers |
| Altcoin research (B1) | None | A research report command; see below |
| Altcoin quick trades (B2) | None | Multi-asset data, strategy, backtest, guards |
| Base currency | USD | CAD account, CAD-denominated ledger for tax |

## Build order

Each step ends with tests passing and a paper-mode run.

1. **Buckets.** Config gains `[buckets.btc]` and `[buckets.alts]` with their own
   starting cash and caps. `PaperBroker`, journal and ledger become per-bucket.
2. **Route comparison.** `btc-agent route --amount 100`: fetch `BTC/CAD`, `USDT/CAD`
   and `BTC/USDT` order books, compute BTC received each way after taker fees and
   spread, print both and the winner. The agent uses the winner for BTC buys.
3. **Staged BTC entry.** New strategy `staged_entry`: first tranche 20% of the bucket,
   remaining tranches released by rule (default proposal: one tranche per further 10%
   fall from the last buy price, and a time fallback so cash is not idle forever).
   Backtest it against lump sum, weekly DCA and the existing 200-day trend rule.
4. **Research report.** `btc-agent research`: for a fixed universe (top coins by
   market cap listed on the chosen exchange), collect measurable facts per coin -
   liquidity and volume, 30/90/365-day momentum, volatility, drawdown, exchange
   listings/delistings, developer activity, scheduled token unlocks, regulatory
   actions - each with its source and date. Output is a ranked table plus the
   evidence. It ranks and flags; it does not forecast prices.
5. **Altcoin trading.** Only after step 4 exists and a strategy has passed a
   cost-aware, out-of-sample backtest. Starts in paper mode with its own small
   per-order cap. Realised profit sweeps to bucket A on a schedule.

## Things the builder must be straight about

- The repository's own research and backtests found no trading rule that reliably
  beats holding BTC, and that most retail bots lose money to fees and over-tuned
  backtests. Short-term altcoin trading is the highest-risk part of this plan. With
  $500 and fees near 0.4-0.8% per trade, a round trip costs roughly 1-1.6% before
  any edge. Report backtest results as they are.
- Research can establish facts (liquidity, listings, unlocks, activity). It cannot
  establish which coin goes up in 3-9 months. Keep those two things visibly separate
  in every report.
- Frequent automated trading points toward business income for Canadian tax, and
  every crypto-to-crypto trade (including into and out of USDT) is a taxable
  disposition. The ledger must record each leg in CAD.

## Open questions for the owner (ask before building the step they block)

1. **Step 3:** Is the $400 for buying dips only, or also for adding as price rises?
   What triggers each tranche, and how big is each?
2. **Step 3/5:** Can the $400 really be used for altcoin trades? That conflicts with
   "keep the two $500 separate". Default if unanswered: no, buckets stay separate.
3. **Step 2:** Which exchange? USDT availability must be checked first: Canadian
   regulators have restricted USDT on registered platforms, and this has not been
   verified for any specific exchange. If USDT is not available, compare USDC or the
   exchange's CAD->USD conversion instead.
4. **Step 5:** What counts as a "quick trade" (hours, days, weeks)? What is the
   largest loss on bucket B that stops altcoin trading altogether?
5. **All:** Whose account and API key, and who approves the switch from paper to live?
