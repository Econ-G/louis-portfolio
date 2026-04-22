# Project Qualification Warehouse

This file is the compact source of truth for converting project work into resume bullets, interview talking points, and AI-generated application materials.

## How To Use

Give an AI agent one project block and ask:

`Write 3-5 resume bullets for [role] using only the evidence below. Prioritize measurable outcomes, technical depth, and business impact. Do not invent metrics.`

For updates, replace numbers only when the underlying report or output file changes.

---

## 1. Non-Retail Credit Risk Framework

### Project summary

Built an end-to-end Basel-style commercial credit risk framework in Python for a synthetic portfolio of 10,000 non-retail obligors. The project estimates PD, LGD, and EAD, aggregates them into expected loss, and stress-tests portfolio loss with a single-factor Vasicek model. The workflow mirrors model development in an AIRB environment: parameter modeling, validation, challenger comparison, portfolio aggregation, stress testing, and documentation.

### Strong evidence and measurable outcomes

- Portfolio scale: 10,000 obligors, $3.33T committed exposure, $2.66T EAD.
- PD model: logistic regression with 0.819 test AUC, 0.510 KS, 0.004 PSI.
- Champion-challenger testing: logistic model outperformed GBM challenger, 0.819 vs 0.794 test AUC.
- LGD model: fractional logit achieved 0.118 test MAE versus 0.125 for segmented challenger.
- EAD model: bucketed CCF approach delivered $5.3M MAE and 11.3% MAPE on defaulted backtest.
- Portfolio expected loss: $11.84B, or 44.5 bps of EAD.
- Monte Carlo stress engine: 50,000 paths; mean loss matched closed-form EL within 0.3%.
- Tail risk output: 99.9% VaR of $69.05B and unexpected loss of $57.18B, equal to 215 bps of EAD.
- Stress severity: 1-in-100 macro scenario increased EL to 3.77x base.

### Qualification signal

This project shows bank-style quantitative risk capability rather than generic modeling. It demonstrates credit parameter modeling, validation discipline, regulatory intuition, and portfolio-loss thinking in one coherent framework.

### Best bullet ingredients

- Basel / AIRB / commercial credit risk
- PD / LGD / EAD / expected loss
- logistic regression, fractional logit, CCF modeling
- champion-challenger validation
- AUC, KS, PSI, MAE, MAPE
- Vasicek stress testing, Monte Carlo, VaR
- portfolio-level loss aggregation

### AI-ready bullet prompt seed

Use this project to position me for Quant Risk, Model Validation, Credit Risk, Risk Analytics, or Banking Analyst roles. Emphasize that I built a production-style framework covering PD, LGD, EAD, EL, validation, and stress testing, and cite the model-performance and tail-risk metrics above.

---

## 2. Copper Market Intelligence

### Project summary

Built an end-to-end Python commodity research workflow for LME copper that combines macro factor analysis, structured 12-month scenario design, and risk monitoring. The project pulls FRED and Yahoo Finance data, quantifies macro sensitivities with regression, generates bull/base/bear price paths, and measures volatility and tail risk for trading-desk style monitoring.

### Strong evidence and measurable outcomes

- Dataset coverage: January 2014 to March 2026 with 146 monthly observations.
- Current market framing in report: copper at $12,869/t as of March 16, 2026.
- Regression framework: OLS with HC3 robust errors and 0.31 adjusted explanatory power level reported as R-squared 0.31.
- Dominant macro driver: 1% USD appreciation associated with 1.45% copper price decline.
- Secondary drivers: EM equities beta +0.18 and US 10Y yield beta +0.07, both statistically significant in report.
- Scenario framework: bull $11,500/t, base $9,500/t, bear $8,000/t.
- Probability-weighted 12-month target: $9,625/t.
- Risk metrics: 7.4% annualized return, 23.6% full-period volatility, 30.6% current 30-day volatility, 32.0% 90-day volatility.
- Drawdown and tail metrics: maximum drawdown of 33.5%, 95% 1-day historical VaR of 2.26%, and 95% CVaR of 3.29%.

### Qualification signal

This project shows macro research discipline, scenario thinking, and risk reporting rather than just charting. It is strong evidence for commodity research, macro strategy, trading support, and market-risk style roles.

### Best bullet ingredients

- commodity research, copper, macro drivers
- FRED API, Yahoo Finance, Python notebooks
- factor regression, robust standard errors
- scenario modeling, fan chart, price targets
- rolling correlation, volatility, drawdown
- historical VaR, CVaR, Monte Carlo comparison
- decision support for trading or research

### AI-ready bullet prompt seed

Use this project for Macro Research, Commodity Research, Market Risk, Sales & Trading, or Quant Research roles. Focus on the regression-based macro insight, explicit scenario probabilities and targets, and the risk dashboard outputs.

---

## 3. North American Energy Equity Research Platform

### Project summary

Built a sell-side-style equity research platform in Python covering five North American energy names across E&P, midstream, and regulated utilities. The framework separates macro assumptions, realized price bridges, operating drivers, financial policy, and valuation logic, then runs four macro scenarios through each company to generate cross-name recommendations and a compiled research note.

### Strong evidence and measurable outcomes

- Research universe: 5 companies across 3 subsectors, CNQ, EOG, ENB, NEE, and SO.
- Scenario engine: 4 macro cases, Bear, Base, Bull, and Stagflation.
- Architecture depth: 4 explicit modeling layers plus company-specific configs.
- Company coverage output: ratings and scenario-based upside/downside for all 5 names.
- Quantified commodity torque: bull/bear EBITDA ratio of 2.59x for CNQ and 2.20x for EOG, versus about 1.0x for ENB, NEE, and SO.
- Generated actionable positioning: identified CNQ as top pick and long-CNQ/short-ENB as pair trade.
- Deliverables included a macro dashboard, sector database, chart pack, and compiled PDF initiation note.

### Qualification signal

This project demonstrates that I can turn raw data and company-specific assumptions into an institutional-style research product. It is strong for equity research, energy coverage, valuation, strategy, and buyside or sell-side analytical roles.

### Best bullet ingredients

- equity research platform
- scenario analysis across subsectors
- Python financial modeling
- macro-to-company transmission
- realized price bridge, operating model, capital policy
- valuation, pair trade, ratings framework
- chart automation, PDF research note

### AI-ready bullet prompt seed

Use this project for Equity Research, Investment Banking, Asset Management, Energy Research, or Investment Analyst roles. Emphasize the multi-company platform design, scenario engine, and cross-name recommendation output, not just single-stock modeling.

---

## 4. SOYB Options Analysis Tool

### Project summary

Built a live Python options pricing and trade-management tool for a SOYB call position using Black-Scholes pricing, full Greeks, exit scoring logic, and automated report delivery. The system combines options analytics with market context, generates mobile-friendly HTML reports, and runs on a fixed intraday schedule to support real trading decisions.

### Strong evidence and measurable outcomes

- Live position tracked: SOYB $25 call expiring 2026-05-15, 10 contracts, $300 entry cost.
- Outcome documented in project bullets: 104% ROI on the live trade.
- Analytics stack: Black-Scholes pricing plus Delta, Gamma, Theta, Vega, and Rho.
- Recommendation engine: 6-factor exit score driving HOLD, MONITOR, TRIM, and SELL outputs.
- Automation cadence: scheduled 3 times daily at 9:40, 11:30, and 15:30 ET.
- Distribution layer: self-contained mobile HTML dashboard synced by OneDrive.
- Scenario output: 21-point profit grid from $23 to $28 underlying in $0.25 steps.
- Example run evidence: identified core exit zone at $25.00 to $26.00 and best exit point near $26.00.

### Qualification signal

This project proves practical derivatives knowledge, systematic decision design, and automation under live-market conditions. It is especially strong for trading, quant, derivatives, fintech, and risk-monitoring roles because it ties analytics directly to execution discipline.

### Best bullet ingredients

- Black-Scholes, Greeks, implied volatility
- options trade management
- live market data and option chain ingestion
- scoring model and signal engine
- scheduled automation
- HTML dashboard and mobile delivery
- real P&L outcome

### AI-ready bullet prompt seed

Use this project for Quant Analyst, Trading, Derivatives, Fintech, or Risk roles. Lead with the live-trade context and 104% ROI, then show that the result came from a systematic Greeks-based framework rather than discretion.

---

## Cross-Project Themes

These themes are safe to reuse across applications when the role needs broader positioning:

- Built Python systems that convert raw financial data into decision-grade outputs rather than one-off notebooks.
- Combined modeling with communication by producing executive summaries, dashboards, charts, and research-note style outputs.
- Used measurable validation and risk metrics instead of qualitative claims alone.
- Worked across credit risk, commodities, equity research, and derivatives, showing range across banking, markets, and risk functions.
- Designed projects in a way that is explainable in interviews: business question, model choice, measurable result, and limitation.

---

## Future Update Checklist

When revising this file, update only the facts below:

- Latest portfolio, return, or market values
- Model metrics such as AUC, MAE, VaR, or volatility
- Coverage universe size
- Number of scenarios, paths, reports, or scheduled runs
- Any realized P&L or decision outcome you can defend

Do not add any metric here unless it appears in a report, output table, chart, or run log.
