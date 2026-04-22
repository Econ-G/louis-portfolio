# Resume Bullets — SOYB Options Analysis Project

> **ROI: 104%**  
> Use these bullets depending on the role you're targeting.  
> Never use all of them at once — pick 2–3 that best match the job description.

---

## Tier 1 — Lead Bullet (Use This on Every Application)

> Best for: Quant Analyst, Trading, Risk, Financial Engineering, Asset Management

**Developed a live options pricing and trade management system in Python implementing
Black-Scholes derivative pricing, full Greeks computation (Δ/Γ/θ/ν/ρ), and a
semi-quantitative exit algorithm — applied to a live SOYB call position achieving
104% ROI; integrated yfinance API for real-time IV, underlying price, and option
chain data updated 3× daily.**

---

## Tier 2 — Supporting Bullets (Pick 1–2 to Accompany the Lead)

### Model & Algorithm
> Best for: Quant Research, Financial Engineering, Derivatives

- Engineered a 6-factor recommendation engine scoring trade exit urgency (0–10) across
  delta linearity, gamma decay, theta drag-to-premium ratio, extrinsic value remaining,
  and DTE urgency — generating HOLD / MONITOR / TRIM / SELL signals with quantified
  rationale at each market snapshot

- Conducted IV sensitivity analysis across four volatility scenarios (15%–25%),
  quantifying that a 3-point IV compression offsets ~$75 of nominal P&L on a $300-cost
  position, and identified an optimal exit zone ($25.00–$26.00 underlying) where gamma
  decay, delta linearity, and theta drag simultaneously reach critical thresholds

### Automation & Data Pipeline
> Best for: Quant Developer, Data Science in Finance, Fintech

- Automated a real-time market intelligence pipeline integrating yfinance API for
  option chain bid/ask mid-pricing, implied volatility, soybean futures (ZS=F), and
  VIX; computed RSI-14, MA5/MA20 momentum signal, overnight gap, and intraday volume
  ratio to produce a daily T-strategy intraday note — scheduled via Windows Task
  Scheduler at 9:40 / 11:30 / 15:30 ET

- Deployed a self-contained mobile trade dashboard (HTML/CSS, chart embedded as
  base64) auto-synced via OneDrive, reducing decision latency from "check desktop" to
  a 10-second phone glance at any market checkpoint

### Risk Management
> Best for: Risk Analyst, Portfolio Analyst, Compliance / Risk at IB

- Designed a structured exit discipline framework for a leveraged call position:
  defined stop-loss at 50% premium loss ($0.15), first take-profit at +20% return,
  core exit zone at delta 0.50–0.78 (gamma past peak, theta drag ≤3.5%/day), and
  a hard ceiling at delta >0.80 where extrinsic value is exhausted — framework
  successfully protected position through a +104% return outcome

### Market Analysis
> Best for: Macro / Commodity-focused roles, Research Analyst

- Integrated multi-asset macro context (ZS=F soybean futures, CBOE VIX, SOYB
  RSI-14 and volume ratio) into a daily analyst commentary module, automatically
  flagging commodity tailwinds/headwinds, risk-off environments, and overbought
  conditions as reasons to hold or trim — bridging Greeks-based signals with
  fundamental market context

---

## Role-Specific Versions

### For Hedge Fund / Prop Trading
> Emphasise P&L, live execution, and systematic discipline

> "Managed a directional options position (SOYB $25 call, 10 contracts) from
> entry through a 104% ROI outcome using a Python-built Black-Scholes pricing
> engine with real-time Greeks monitoring; implemented a systematic exit-scoring
> model combining delta linearity, gamma decay rate, and theta drag budget to
> remove emotional bias from profit-taking decisions"

---

### For Investment Banking (S&T / Derivatives)
> Emphasise model rigour and product knowledge

> "Built a European call pricing and sensitivity tool using Black-Scholes with
> full Greeks (Δ, Γ, θ, ν, ρ); constructed a 21-point profit/loss grid ($23–$28
> underlying, $0.25 steps) and four-scenario IV sensitivity analysis (15%–25%)
> to evaluate exit timing on a live SOYB call position — achieved 104% return"

---

### For Risk / Quantitative Risk Analyst
> Emphasise framework, monitoring, and downside protection

> "Designed and automated a daily Greeks monitoring and exit-signal framework
> for an options position: tracked theta decay rate as % of premium (flagging
> >3.5%/day), delta progression toward linearity (>0.72 threshold), and gamma
> post-peak decline; 3× daily automated runs via scheduled task with mobile
> alert report — trade closed at 104% ROI within defined risk parameters"

---

### For Data Science / Fintech / Quant Developer
> Emphasise pipeline, automation, and tech stack

> "Built an end-to-end financial data pipeline in Python (numpy, pandas, scipy,
> matplotlib, yfinance, pytz): fetched live option chain, computed Black-Scholes
> Greeks, scored 6-factor exit signals, rendered a self-contained mobile HTML
> dashboard with embedded charts, and scheduled 3× daily execution via Windows
> Task Scheduler — applied to a live options trade achieving 104% ROI;
> open-sourced on GitHub (Econ-G/SOYB-option-analysis)"

---

## Skills Line to Add Alongside These Bullets

```
Derivatives Pricing · Black-Scholes · Options Greeks (Δ Γ θ ν ρ) ·
Implied Volatility · Python (numpy · pandas · scipy · matplotlib) ·
yfinance API · Financial Modelling · Risk Management · Quantitative Analysis
```

---

## What Recruiters Are Actually Scanning For (Research Summary)

Based on current job postings at hedge funds, prop trading firms, and IBs:

| What they want | How this project delivers it |
|---|---|
| **Derivatives / options knowledge** | Built BS from scratch; computed all 5 Greeks; understands IV, moneyness, time value |
| **Python proficiency** | 600+ line production script: numpy, scipy, pandas, matplotlib, API calls, scheduling |
| **Quantitative decision frameworks** | 6-factor scoring model with defined thresholds, not discretionary |
| **Real P&L context** | Live trade, not a backtest — 104% ROI with documented entry/exit logic |
| **Risk management mindset** | Stop-loss, theta budget, delta ceiling, extrinsic value monitoring |
| **Data pipeline / automation** | 3× daily scheduled pipeline, mobile dashboard, OneDrive delivery |
| **Market awareness** | ZS=F, VIX, RSI, volume ratio, gap analysis integrated into signals |
| **GitHub / version control** | Public repo: Econ-G/SOYB-option-analysis |
| **Communication of quant ideas** | HTML report auto-generates plain-English analyst commentary from model outputs |

---

## One Thing to Add If Asked in an Interview

> *"The most important insight from this project wasn't the return —
> it was building the discipline to know when NOT to hold.
> The exit algorithm explicitly models the point where holding an option
> stops being an options trade and starts being a synthetic long equity position.
> That transition — delta above 0.72, gamma past peak — is where most retail
> option buyers give back gains. The tool makes that threshold explicit and
> unemotional."*
