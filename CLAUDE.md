# btc-agent

Rules-based Bitcoin agent in Python: daily trend read, cost-aware backtests, paper
trading, guarded live trading through ccxt. `README.md` has the research and results.

**Next work: build the monitoring system in `docs/MONITOR_SPEC.md`.** Read it
before changing code. It is the owner's brief and takes priority over
`docs/PLAN.md` (Joe's earlier plan), whose trading steps are on hold. `PLAN.md`
still has open questions the owner must answer before the parts they block are built.

## Commands

```bash
pip install -e ".[dev]"
pytest                       # must pass before every commit
btc-agent fetch              # daily BTC history -> data/btc_daily.csv
btc-agent backtest
btc-agent analyze            # add --prices data/btc_daily.csv when offline
btc-agent run                # one decision cycle (paper mode by default)
btc-agent status
```

## Layout

- `btc_agent/strategies.py` - price series -> target BTC weight (0..1), no look-ahead
- `btc_agent/backtest.py` - simulation with costs, walk-forward test, DCA
- `btc_agent/agent.py` - one decision cycle: guards, sizing, order, journal
- `btc_agent/broker.py` - `PaperBroker` (simulated) and `CcxtBroker` (real exchange)
- `btc_agent/ledger.py` - trade log with running average cost (for tax)
- `btc_agent/config.py`, `config.example.toml` - settings; `config.toml` is gitignored
- `state/` (gitignored) - paper balances, journal, trades

## Rules that must not be weakened

- **Monitoring and simulation only** until the owner explicitly authorizes trading
  in this chat. Do not place trades, connect funded or trading-enabled API keys,
  or move funds. Public market data needs no keys.

- Paper mode stays the default. Real orders need `mode = "live"` and
  `BTC_AGENT_LIVE=yes-real-money`.
- No withdrawal code, ever. API keys come only from environment variables and are
  never written to a file or committed.
- Keep the per-order cap, allocation cap, daily order limit, `STOP` file and
  stale-data halt. New trading paths must go through the same guards.
- Every new strategy gets a backtest with fees and an out-of-sample test before it
  can trade, and its results are reported as they come out, including when it loses.
- Never present a forecast as fact. Research output is evidence with sources, not a
  price prediction.
- Live and validate modes have never been run against a real exchange. Say so until
  someone has done it.
