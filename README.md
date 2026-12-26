<div align="center">

# polymarket-updown-lab

**Paper-trading & out-of-sample research on Polymarket 5m/15m crypto prediction markets (Python engine + Go market maker). Verdict: no tradable edge after fees.**

[![Tests](https://github.com/emoubarak/polymarket-updown-lab/actions/workflows/tests.yml/badge.svg)](https://github.com/emoubarak/polymarket-updown-lab/actions/workflows/tests.yml)
[![License: MIT](https://img.shields.io/badge/license-MIT-3a9bff)](LICENSE)
![Status: Research Snapshot](https://img.shields.io/badge/status-archived%20research-999)

<p>
  <a href="#findings">Findings</a> ·
  <a href="#layout">Layout</a>
</p>

</div>

---

> Archived research snapshot (2026-11-24). All figures come from paper trading against public market data. Nothing here is investment advice.

## Findings

| Stage | Work | Outcome |
|---|---|---|
| Directional strategies | 6 strategies in live paper trading | Losses or measurement artefacts |
| Backtesting | Harness over Polymarket's history and Binance | The apparent directional edge was lookahead; settlement follows the Chainlink oracle, not Binance |
| Favorite-longshot premium | Buy the favorite at 0.85 to 0.95 late in the window, hold to settlement | Present but thin; the naive version fails out of sample |
| `zlead` | One engine: extreme favorite, volatility-normalised price lead (z >= 1), vetoes | Survives out of sample across months and coins; net edge after fees near zero |
| Market making | Analysis of a profitable wallet's on-chain activity, Python replica, Go rewrite | Its income is mostly liquidity rewards; delta-neutral quoting needs colocation, which was not available from my jurisdiction |

Paper-trading figures for the `zlead` runners in the archived snapshot, [docs/results](docs/results/) ($100 starting
stake per runner; older strategies, event and copy runners are not counted):

- 75 runners that traded, 11,924 trades.
- +$55 net over the 36 runners on 15 minute windows, -$520 over the 39 on 5 minute windows.

The taker fee (`0.07 * p * (1 - p)` per share) was first thought not to be charged, then found on chain in the
transaction receipts, and the paper ledgers were recomputed (`tools/refee_paper.py`). Older notes written before that
correction still say fees are zero.

## Layout

```
pmlab/          Python package, standard library only for paper trading
  engine.py     strategy engine; presets.py composes its variants
  entry.py      the entry decision
  feeds.py      Binance klines, Gamma API, CLOB books, data API
  paper.py      paper broker with latency, depth and adverse selection
  runner.py     paper loop: state, settlement, journal
  correlation.py  simultaneous-loss correlation between runners
market-maker/   Go market maker for BTC 5 minute windows (Phi(d2) pricing, EWMA volatility,
                Avellaneda-Stoikov inventory skew, EIP-712 order signing)
webdash.py      dashboard: standard library server and a Preact app with no build step
research/       backtests and FINDINGS.md, the dated research journal
docs/           strategy notes and archived results
deploy/         watchdog and backup scripts for the paper-trading server
tools/          ledger corrections and measurements
```

## Run it

Paper trading needs Python 3 (tried with 3.14), no packages and no API key.

```bash
git clone https://github.com/emoubarak/polymarket-updown-lab
cd polymarket-updown-lab

# 3 ticks of one paper runner, against live public data
python3 main.py --strategy zlead --interval 15m --underlying btc --ticks 3 --poll 5

# dashboard on http://127.0.0.1:8420
python3 webdash.py --host 127.0.0.1 --strat zlead-btc-15m:state_zlead:zlead.log
```

The runner writes its cash, journal and equity curve to `state_zlead/` (`--state-dir` changes it). Without `--ticks` it
runs until interrupted.

The market maker needs Go 1.26 or later:

```bash
cd market-maker
go build ./... && go test ./...
```

The code also contains order-routing paths (`pmlab/live.py`, the Go `--live` flag). They are disabled unless specific
environment variables are set, and none of the commands above uses them. See [market-maker/README.md](market-maker/README.md).

## Scope

- Owns: the research, the paper-trading runners, their dashboard and a Go market maker.
- Does not: offer a profitable strategy, investment advice or maintenance. The project is archived.

## Data sources

External pages checked 2026-12-24.

- Markets, order books and wallet activity: Polymarket's [Gamma, CLOB and Data APIs](https://docs.polymarket.com/api-reference/introduction). [Public data and authenticated trading](https://docs.polymarket.com/api-reference/authentication) are separate.
- Oracle price (market maker): the code reads `ws-live-data.polymarket.com` without credentials. The current [RTDS documentation](https://docs.polymarket.com/market-data/websocket/rtds) describes another endpoint that requires authentication. The old one was not retested.
- Exchange prices: [Binance](https://developers.binance.com/docs/binance-spot-api-docs/rest-api/market-data-endpoints) (paper trading and market maker), Bitstamp (market maker; its documentation page could not be read).
- Latency tools: Binance, Bitstamp, [Coinbase](https://docs.cdp.coinbase.com/exchange/websocket-feed/overview), [Kraken](https://docs.kraken.com/api/docs/websocket-v2/trade), [OKX](https://www.okx.com/docs-v5/en/) and [Bybit](https://bybit-exchange.github.io/docs/v5/ws/connect) public feeds.
- On-chain checks: public Polygon RPC endpoints (their terms were not checked).
- Placing real orders is [blocked or limited to closing positions in many countries](https://docs.polymarket.com/api-reference/geoblock), and the [terms](https://polymarket.com/tos) forbid getting around it with a VPN.

## Tests

- Go: pricing, inventory, risk limits, wire parsing and signing (42 tests; 2 more only print signing vectors).
- JavaScript: `node webdash_assets/app/format.test.mjs` (the dashboard's formatting helpers).
- Python: no unit tests. CI only checks that the files compile; strategies were validated by backtest and paper runs.

## Design choices

- The entry decision, the coin registry, the sizing and the journal schema each live in one module, shared by the paper
  runner, the backtests and the dashboard, so the code paths cannot drift.
- The paper broker re-reads the order book after a simulated delay, gives up if the price has moved, fills against the
  available depth and lets resting orders fill only when the market trades through them.
- Python where network latency dominates; Go for sub-second re-quoting.
- The Go hot path parses WebSocket messages by hand and keeps all strategy state in one goroutine.

## Limits

- Paper fills are a model: real queue position and market impact are unknown.
- Public APIs and fee rules may have changed since the archive date.
- The research notes keep historical codenames (glossary at the top of `research/FINDINGS.md`), and some code comments
  are in French.

## Further reading

- [research/FINDINGS.md](research/FINDINGS.md): every hypothesis and its verdict.
- [docs/STRATEGY.md](docs/STRATEGY.md): the `zlead` strategy.
- [market-maker/docs/JOURNAL.md](market-maker/docs/JOURNAL.md): the market maker's journal.

## License

All rights reserved. The code, data and research are published for reference only; any reuse needs written permission.
See [LICENSE](LICENSE).
