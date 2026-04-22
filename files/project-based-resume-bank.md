# Project-Based Resume Bank

This file is organized the way a resume project section should work:

- project name
- 2-5 bullets under that same project
- all bullets stay inside the same project block

Use this file when you want to paste one full project entry into a resume without mixing bullets from different projects.

Rule: only use bullets from the same project under one project heading.

---

## 1. Non-Retail Credit Risk Framework

### Suggested project title

**Non-Retail Credit Risk Framework | Python, Logistic Regression, Basel, Monte Carlo Stress Testing**

### Resume bullets

- Built an end-to-end Basel-style commercial credit risk framework in Python for a 10,000-obligor portfolio, modeling PD, LGD, and EAD and aggregating them into expected loss across $3.33T committed exposure and $2.66T EAD.

- Developed a logistic-regression PD model using leverage, EBITDA margin, interest coverage, revenue, and sector/region controls, achieving 0.819 test AUC, 0.510 KS, and 0.004 PSI on held-out validation.

- Implemented champion-challenger testing by benchmarking the PD model against a gradient-boosted alternative; retained the logistic model after it outperformed the challenger on test AUC, 0.819 vs 0.794, while preserving interpretability.

- Estimated LGD with a fractional-logit model and EAD with a CCF-based exposure model, improving LGD test MAE to 0.118 versus 0.125 for a segmented challenger and delivering EAD backtest error of $5.3M MAE and 11.3% MAPE.

- Built a 50,000-path Vasicek Monte Carlo stress engine to quantify tail credit loss, producing a 99.9% portfolio VaR of $69.05B and showing that a 1-in-100 macro shock would raise expected loss to 3.77x the base case.

### Best fit roles

Quant Risk, Credit Risk, Model Validation, Banking Risk Analytics

### Short version

- Built a Basel-style credit risk framework in Python covering PD, LGD, EAD, expected loss, and Vasicek stress testing for a 10,000-obligor portfolio.

- Achieved 0.819 AUC on the PD model, outperformed a GBM challenger, and quantified tail loss with a 50,000-path Monte Carlo engine producing $69.05B 99.9% VaR.

---

## 2. Copper Market Intelligence

### Suggested project title

**Copper Market Intelligence Platform | Python, Macro Factor Modeling, Scenario Analysis, VaR**

### Resume bullets

- Built a macro-driven copper research workflow in Python using FRED and Yahoo Finance data to analyze 146 monthly observations from 2014 to 2026 and support commodity research and trading decisions.

- Ran an OLS factor model with robust standard errors that identified the USD as the dominant macro driver of copper, with the report estimating that a 1% USD appreciation corresponded to a 1.45% decline in copper prices.

- Structured a 12-month bull/base/bear scenario framework with explicit probabilities and copper targets of $11,500/t, $9,500/t, and $8,000/t, yielding a probability-weighted target of $9,625/t.

- Built a risk-monitoring layer covering rolling volatility, drawdown, historical VaR/CVaR, and Monte Carlo comparison; documented 23.6% long-run annualized volatility, 30.6% current 30-day volatility, and 33.5% maximum drawdown.

- Packaged outputs into a trading-desk style research note with factor-regression charts, scenario fan charts, and tail-risk metrics to translate macro signals into decision-ready market views.

### Best fit roles

Macro Research, Commodity Research, Market Risk, Sales & Trading, Quant Research

### Short version

- Built a Python copper research platform combining macro factor regression, scenario analysis, and risk monitoring across 2014-2026 market data.

- Identified the USD as copper’s dominant macro driver and produced a probability-weighted 12-month price target of $9,625/t with VaR/CVaR-based risk reporting.

---

## 3. North American Energy Equity Research Platform

### Suggested project title

**North American Energy Equity Research Platform | Python, Financial Modeling, Scenario Valuation**

### Resume bullets

- Built a sell-side-style equity research platform in Python covering five North American energy names across E&P, midstream, and regulated utilities, with scenario outputs for Bear, Base, Bull, and Stagflation cases.

- Designed a modular modeling architecture separating macro assumptions, realized price bridges, operating drivers, financial policy, and valuation logic, enabling consistent cross-name analysis rather than one-off spreadsheets.

- Quantified subsector sensitivity through scenario torque analysis, showing bull-to-bear EBITDA ratios of 2.59x for CNQ and 2.20x for EOG versus about 1.0x for ENB, NEE, and SO.

- Generated actionable investment conclusions across the covered universe, including identifying CNQ as the top pick and framing a long-CNQ/short-ENB pair trade to isolate commodity upside versus rate-duration drag.

- Produced a complete research deliverable stack including macro dashboard, sector database, chart pack, and compiled PDF initiation note, turning model outputs into institutional-style written analysis.

### Best fit roles

Equity Research, Investment Research, Asset Management, Investment Banking, Energy Research

### Short version

- Built a Python equity research platform covering five North American energy names with four macro scenarios and company-level valuation logic.

- Generated cross-name recommendations and quantified scenario torque, identifying CNQ as the top pick and isolating valuation asymmetry across E&P, midstream, and utility subsectors.

---

## 4. SOYB Options Analysis Tool

### Suggested project title

**SOYB Options Analysis Tool | Python, Black-Scholes, Greeks, Trading Automation**

### Resume bullets

- Developed a live options pricing and trade-management system in Python for a SOYB call position, implementing Black-Scholes pricing, full Greeks, and a six-factor exit-scoring algorithm that supported a documented 104% ROI outcome.

- Computed Delta, Gamma, Theta, Vega, and Rho on live option-chain inputs and converted them into HOLD, MONITOR, TRIM, and SELL recommendations based on convexity decay, delta linearity, theta drag, extrinsic value, and time-to-expiry urgency.

- Built a 21-point profit grid across underlying prices from $23 to $28 in $0.25 increments, identifying a core exit zone of $25.00 to $26.00 and an optimal exit point near $26.00 for the tracked position.

- Automated an intraday market-monitoring pipeline with three scheduled runs per day, ingesting live option-chain data, implied volatility, soybean futures, VIX, RSI, and volume signals to generate same-day trading notes.

- Deployed a self-contained mobile HTML dashboard synced via OneDrive, making live pricing, Greeks, and signal output accessible in a phone-friendly report for faster execution decisions.

### Best fit roles

Quant Analyst, Derivatives, Trading, Fintech, Risk Analytics

### Short version

- Built a live SOYB options trade-management tool in Python using Black-Scholes pricing, full Greeks, and automated exit scoring.

- Applied the framework to a real position with documented 104% ROI and automated three-times-daily monitoring through a mobile HTML dashboard.

---

## Recommended Resume Structure

If your resume has a `Projects` section, use this format:

**Project Name**

- bullet
- bullet
- bullet

Best practice:

- include 2-4 bullets per project
- include 2 projects for most finance resumes
- include 3 projects only if all are highly relevant to the target role
- keep each project internally coherent instead of mixing domains

---

## Recommended Pairings By Role

### Quant Risk / Credit Risk

- Non-Retail Credit Risk Framework
- SOYB Options Analysis Tool or Copper Market Intelligence

### Trading / Derivatives

- SOYB Options Analysis Tool
- Copper Market Intelligence

### Equity Research / Asset Management

- North American Energy Equity Research Platform
- Copper Market Intelligence

### Investment Banking

- North American Energy Equity Research Platform
- Non-Retail Credit Risk Framework or Copper Market Intelligence

### Macro / Commodity Research

- Copper Market Intelligence
- North American Energy Equity Research Platform
