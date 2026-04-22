# SOYB Call Option Analysis Tool

A semi-quantitative options analysis and trade management tool for a SOYB call position, with live market data, Greek-based exit signals, and a mobile-friendly HTML report that auto-syncs via OneDrive.

---

## Position

| Parameter | Value |
|---|---|
| Underlying | SOYB (Teucrium Soybean Fund) |
| Option type | Call (European BS pricing) |
| Strike | $25.00 |
| Expiration | 2026-05-15 |
| Contracts | 10 |
| Entry price | $0.30 |
| Multiplier | 100 shares/contract |
| Entry cost | $300 total |

---

## Features

### Live Data (yfinance)
- Current SOYB underlying price
- Option chain bid/ask mid-price and implied volatility
- Auto-calculated DTE from today's date
- Soybean Futures (ZS=F) daily change
- VIX risk-on/off context
- SOYB intraday range, overnight gap, volume vs 10-day average
- RSI-14 and MA5/MA20 trend signal

### Black-Scholes Pricing Engine
- Theoretical call price
- Full Greeks: Delta, Gamma, Theta (per calendar day), Vega, Rho
- Profit table: underlying $23–$28 in $0.25 steps
- IV sensitivity curves: 15%, live IV, 20%, 25%

### Optimal Exit Zone Algorithm
Combines four semi-quantitative rules:
1. **Gamma Peak Rule** — Gamma peaks ATM; once declining, convexity premium is consumed
2. **Delta Linearity** — Delta > 0.72 means option behaves like stock; leverage gone
3. **Theta Drag Budget** — Daily decay > 3.5% of option value is punishing
4. **Profitability Gate** — Exit zone only valid where P&L > 0

### Recommendation Engine (0–10 Score)
Scored each run from 6 factors:

| Factor | Max pts |
|---|---|
| Profit already captured | 2.5 |
| Delta linearity (convexity remaining) | 2.0 |
| Gamma past its peak | 1.5 |
| Theta drag % of premium | 2.0 |
| Extrinsic value remaining | 1.0 |
| DTE urgency | 1.0 |

| Score | Signal |
|---|---|
| 0–3 | **HOLD** |
| 3–5 | **MONITOR** |
| 5–7 | **TRIM 30–50%** |
| 7–10 | **SELL** |

### T-Strategy (Intraday) Note
The 9:40 AM run interprets morning gap direction, volume ratio, and realized intraday range to produce a same-day trading note — whether morning momentum favors holding, trimming at open, or waiting for bounce confirmation.

---

## Output Files

| File | Description |
|---|---|
| `soyb_option_analysis.png` | 6-panel chart: profit curve, Delta, Gamma, Theta, IV sensitivity |
| `soyb_report.html` | Self-contained mobile report (chart embedded as base64) |
| `run_log.txt` | Appended log from scheduled runs |

---

## Scheduled Runs (Windows Task Scheduler)

Three daily runs aligned to Toronto/Eastern market hours:

| Time (ET) | Purpose |
|---|---|
| 9:40 AM | Post-open volatility — T-strategy entry signal |
| 11:30 AM | Midday — trend confirmation or reversal check |
| 3:30 PM | Pre-close — overnight hold vs exit decision |

The `run_analysis.bat` launcher sets `SOYB_HEADLESS=1` so matplotlib runs without opening a window.

Register tasks:
```powershell
schtasks /create /tn "SOYB Option Analysis 0940" /tr "C:\path\to\run_analysis.bat" /sc DAILY /st 09:40 /f
schtasks /create /tn "SOYB Option Analysis 1130" /tr "C:\path\to\run_analysis.bat" /sc DAILY /st 11:30 /f
schtasks /create /tn "SOYB Option Analysis 1530" /tr "C:\path\to\run_analysis.bat" /sc DAILY /st 15:30 /f
```

---

## Phone Access

`soyb_report.html` lives inside an OneDrive-synced folder. Open the **OneDrive app** on your phone → navigate to the file → open in browser. No internet required after sync. Report includes:

- Color-coded action signal banner with score bar
- Position snapshot (live Greeks, P&L, daily theta cost)
- Market context grid (trend, RSI, gap, volume, ZS=F, VIX)
- Analyst view: auto-generated bullet points for why to sell or hold
- T-strategy intraday note
- Core exit zone with best exit price
- Interactive profit table (exit zone rows highlighted)
- Embedded chart

---

## Requirements

```
numpy
pandas
matplotlib
scipy
yfinance
pytz
```

Install:
```bash
pip install numpy pandas matplotlib scipy yfinance pytz
```

---

## Usage

```bash
# Interactive (shows chart window)
python soyb_option_analysis.py

# Headless / scheduled (no window)
SOYB_HEADLESS=1 python soyb_option_analysis.py
```

Edit the fixed parameters at the top of the script to adapt to a different position:

```python
TICKER     = "SOYB"
K          = 25.00        # strike
EXPIRY     = "2026-05-15" # expiration
entry      = 0.30         # your fill price
contracts  = 10
multiplier = 100
r          = 0.0370       # risk-free rate
```

---

## Why IV Differs Between Brokers

IV is back-calculated from option price, not directly observed. Discrepancies between brokers (e.g. Wealthsimple vs yfinance) arise from:

1. **Timestamp** — broker may show EOD or last-trade IV; yfinance pulls a different snapshot
2. **Price input** — bid, ask, last-trade, or mid-price all give different IV
3. **Model** — SOYB options are American-style; brokers use binomial/BAW models; this script uses Black-Scholes (European), which slightly understates early-exercise premium
4. **Dividend adjustment** — SOYB pays distributions; dividend-adjusted models shift all Greeks

For execution, trust your broker's Greeks. Use this tool for scenario analysis and exit planning.

---

## Disclaimer

For personal trade management and educational use only. Not financial advice.
