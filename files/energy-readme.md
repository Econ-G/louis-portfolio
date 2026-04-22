# North American Energy Equity Research Platform

Sell-side-style equity research project covering five North American energy names across upstream (E&P), midstream, and regulated power. Delivers a Python modelling framework with four explicit layers, four macro scenarios, a sector database, charts, and a compiled PDF initiation note.

---

## Executive Summary

We initiate coverage on a five-name NA energy universe spanning E&P (**CNQ**, **EOG**), midstream (**ENB**), and regulated power (**NEE**, **SO**). Our framework runs four macro scenarios — Bear / Base / Bull / Stagflation — through company-specific operating, financial-policy, and valuation layers.

### Headline conclusion

**E&P carries the torque, utilities carry the visibility, and midstream sits uncomfortably in the middle.**

| Ticker | Subsector  | Rating | Base Upside | One-line thesis |
|--------|------------|--------|-------------|-----------------|
| CNQ    | E&P        | **BUY**  | +36% bull / -20% base | Best-in-class low-decline assets + 100%-of-FCF return policy; bull-case torque with balance-sheet protection |
| EOG    | E&P        | **BUY**  | +42% bull / -8% base  | Strongest US shale capital discipline; near-zero leverage; Utica optionality |
| ENB    | Midstream  | **SELL** | -30% across cases     | Yield-proxy pricing masks rate-sensitivity and 6.5x leverage; no torque offsets |
| NEE    | Utility    | **HOLD** | -64% mult / +79% DDM  | Multiple-vs-DDM tension flags long-duration rate-base growth already priced in |
| SO     | Utility    | **BUY**  | +15% DDM / -21% mult  | Vogtle-complete, data-center load, constructive SE regulation at discount to NEE |

### Key findings

- **Commodity torque (Bull/Bear EBITDA ratio):** CNQ 2.59x, EOG 2.20x, ENB/NEE/SO ≈ 1.0x
- **Top pick:** CNQ — cycle torque with downside protection from low-decline assets
- **Pair trade:** long CNQ / short ENB — isolates commodity upside against rate-duration drag
- **Stagflation asymmetry:** every name underperforms base case because cost inflation flows faster than commodity prices reprice; E&P with netback discipline holds up best

---

## Architecture

Four explicit layers (not a spreadsheet, a platform):

1. **Macro** — WTI, Brent, Henry Hub, USD/CAD, US 10Y, CPI / service-cost inflation, power-demand growth
2. **Realized price bridge** — benchmark → quality differential → transport/basis → realized price (per segment)
3. **Operating** — `EPSegment` / `MidstreamAsset` / `UtilitySegment` each with their own driver (production, throughput, or rate base)
4. **Financial policy** — `CapexEngine` (3 modes: `plan`, `maintenance_pct`, `rate_base_growth`); `CapitalReturnPolicy` with leverage-band tiering and two funding modes (`residual_to_debt` for E&P/midstream, `growth_funded_mixed` for utilities)

Each company is a config that plugs into the platform — the engine itself has no business-model assumptions baked in.

---

## Repository layout

```
Energy/
├── scripts/
│   ├── energy_platform.py   # Core platform — 4 layers, dataclasses
│   ├── lib.py               # Data loading helpers
│   └── pull_data.py         # yfinance + FRED/yf-fallback data pull
├── models/
│   ├── cnq/cnq_model.py     # E&P deep model (5 segments, WCS diffs)
│   ├── nee/nee_model.py     # Utility deep model (FPL + NEER)
│   ├── eog/eog_model.py
│   ├── enb/enb_model.py
│   └── so/so_model.py
├── macro/macro_dashboard.py # Macro snapshot + driver transmission matrix
├── scenarios/scenarios.py   # 4-case engine × 5 names
├── sector_db/sector_db.py   # Cross-company quant + catalysts/risks
├── charts/make_charts.py    # Matplotlib figures for the note
└── note/
    ├── energy_note.tex      # LaTeX source (6-page sell-side note)
    └── energy_note.pdf      # Compiled PDF
```

---

## Reproducing the results

```bash
# 1. Pull data
python scripts/pull_data.py

# 2. Run any individual company model
python models/cnq/cnq_model.py
python models/nee/nee_model.py

# 3. Run all scenarios across all names
python scenarios/scenarios.py

# 4. Build macro dashboard + sector database
python macro/macro_dashboard.py
python sector_db/sector_db.py

# 5. Generate charts + compile the note
python charts/make_charts.py
cd note && pdflatex energy_note.tex
```

Requires: `pandas`, `numpy`, `yfinance`, `matplotlib`, MiKTeX (or any LaTeX distribution) for PDF compilation.

---

## Design principles

- **Policy regimes, not fixed rules.** Capital returns flex with leverage-band state, not a static 60/25/15 split.
- **Company-specific capex.** Some names are maintenance-heavy and FCF-focused; some are rate-base-growth-driven. The engine supports both.
- **Realized price bridge.** No segment revenue maps directly from a headline benchmark — quality diff and basis are always visible.
- **Operating and financial layers stay separate.** Makes it clear whether upside comes from assets, commodity leverage, balance sheet, capital returns, or multiple.

---

## Disclaimer

This project is a personal / educational exercise. All numbers are illustrative; not investment advice.
