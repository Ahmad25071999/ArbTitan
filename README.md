
# ArbTitan

ArbTitan is a **research-grade crypto arbitrage framework** focused on **triangular and multi-hop routes**.
It is exchange/chain agnostic by default, with adapters you can extend later (e.g., Solana Jupiter, CEXs via CCXT).

> ⚠️ Educational use only. No financial advice. Dry-run execution by default.

---

## Features
- Route scanning for **triangular arbitrage** (A→B→C→A)
- Profitability in **basis points (bps)** after fees & slippage buffers
- **Dry-run executor** (safe prints) and JSON logs
- Clean module boundaries to plug in **real order books** later

## Quickstart

```bash
python -m venv .venv && source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
cp .env.example .env

# Scan synthetic orderbooks for arbs among a small token set
python -m src.main scan --tokens USDC,SOL,JUP,RAY,BONK --venue DEMO --min-bps 10

# Backtest with a sample CSV of mid prices (demo)
python -m src.main backtest --prices data/sample_prices.csv --base USDC --tokens SOL,RAY,BONK --fee-bps 6 --slip-bps 7
```

## Project Layout
```
ArbTitan/
├─ src/
│  ├─ core/            # route math, graph utils
│  ├─ data/            # providers & loaders (synthetic, csv)
│  ├─ execution/       # dryrun exec; real adapters later
│  └─ main.py          # CLI
├─ data/
│  └─ sample_prices.csv
├─ tests/
├─ .github/workflows/ci.yml
├─ requirements.txt
├─ .env.example
├─ .gitignore
└─ LICENSE
```

## Next steps (when you're ready)
- Add a **Jupiter** adapter (fetch quotes, parse routes, compute effective bps)
- Add **CCXT** for CEX triangle routes
- Persist **fills** and **inventory PnL** in `/artifacts`

## Safety
- Default executor is **DRY-RUN**. Real trading requires explicit adapters + keys in `.env` that you must add yourself.
