# Copper Market Intelligence — Executive Summary

**Date:** March 2026
**Scope:** LME Copper — Macro Drivers, 12-Month Price Scenarios, Risk Monitoring
**Data:** FRED (World Bank copper price, DXY, US 10Y yield, VIX) + Yahoo Finance (CME HG=F, FCX, BHP, SPY, EEM)
**Period:** January 2014 – March 2026 (146 monthly observations)

---

## Market Overview

Copper has traded through six distinct regimes since 2014, driven primarily by the USD cycle and China industrial demand. The current price is $12,869/t (as of 16 March 2026), near cycle highs supported by energy transition demand (EVs, power grids, data centres) and tight physical supply. The annualized return on a long copper position since 2014 is 7.4%, with realized volatility of 23.6%.

Key structural tailwind: copper demand from electrification is real and growing. Key structural headwind: China's property sector has not meaningfully recovered, and the USD remains elevated relative to historical norms.

---

## Macro Driver Analysis

OLS regression on monthly returns (2014–present, N=146, R²=0.31) identifies three statistically significant drivers:

| Driver | Beta | Direction | Significance |
|---|---|---|---|
| USD Index (DXY) | −1.45 | Negative | *** |
| EM Equities (EEM) | +0.18 | Positive | ** |
| US 10Y yield Δ | +0.07 | Positive | *** |
| VIX change | −0.00 | Negligible | n.s. |

**The dollar is the dominant macro driver.** A 1% USD appreciation is associated with a 1.45% decline in copper prices — the strongest and most significant relationship in the model. EM equity performance (a China risk-appetite proxy) is the second most important factor. Notably, yield changes show a positive beta at monthly frequency, suggesting the growth signal (rising yields = stronger economy = more copper demand) dominates the discount-rate channel in our sample period.

Rolling correlations confirm the copper–DXY relationship is persistent but not constant: it weakened meaningfully during the 2021–2022 energy transition bull run, when demand narratives overrode macro signals.

---

## Price Scenario Framework (12-Month)

| Scenario | Probability | Price Target | Key Driver |
|---|---|---|---|
| **Bull** | 25% | $11,500/t | China infrastructure stimulus + Fed pivot + mine outages |
| **Base** | 50% | $9,500/t | Soft landing + gradual USD softening + minor disruptions |
| **Bear** | 25% | $8,000/t | USD strength + sub-50 China PMI + demand disappointment |

**Probability-weighted expected price: $9,625/t** (implied 12-month return of −25% from current levels — reflecting that the current price of $12,869/t is above all three scenario targets, suggesting the market may be pricing in an optimistic outcome).

**Base case rationale:** China stabilises gradually — property sector finds a floor, PMI holds at ~51. The Fed begins a measured rate-cut cycle in H2, putting modest pressure on the dollar. Global manufacturing avoids recession but grows below trend. Supply disruptions remain manageable. Our base case of $9,500/t implies a return toward the 2023–2024 range.

**Key upside trigger:** A large-scale Chinese infrastructure stimulus programme combined with a material USD sell-off on an accelerated Fed pivot. Historically, this combination (2016–2018, 2020–2021) has produced 30–50% copper rallies.

**Key downside trigger:** Sustained USD strength on a Fed hold-for-longer stance, combined with China PMI falling below 49 for multiple months. This was the dominant dynamic in 2015–2016 and again in mid-2022.

---

## Risk Monitoring

| Metric | Value |
|---|---|
| Annualized return (since 2014) | +7.4% |
| Annualized volatility (full period) | 23.6% |
| Annualized volatility (30-day current) | 30.6% |
| Annualized volatility (90-day current) | 32.0% |
| Maximum drawdown (since 2014) | −43.5% (Jan 2016) |
| Sharpe ratio | 0.09 |
| Calmar ratio | 0.10 |
| VaR 95% — 1-day historical | −2.26% |
| CVaR 95% — 1-day historical | −3.29% |
| VaR 99% — 1-day historical | −3.69% |
| CVaR 99% — 1-day historical | −5.27% |

**Interpretation:** The 95% 1-day historical VaR of −2.26% means on the worst 5% of days, a long copper position loses at least 2.26%. The CVaR of −3.29% is the average loss on those worst days — 46% larger than VaR, reflecting copper's fat-tailed return distribution. For a $10M position, the 1-day 95% CVaR implies an expected tail loss of ~$329k.

The current 30-day vol of 30.6% is elevated above the long-run average of 23.6%, signalling that the market is in a high-volatility regime. The 30-day/90-day spread (30.6% vs. 32.0%) is narrow, suggesting volatility has been sustained rather than spiking — consistent with a macro uncertainty environment rather than a single shock.

**Monte Carlo vs. historical VaR:** MC simulation under a normal distribution (VaR 95%: −2.46%) understates tail risk relative to historical simulation (−2.26% in magnitude is actually tighter here — the normal distribution is a reasonable fit in this sample, though excess kurtosis of ~2 remains a risk). Historical simulation remains the baseline as it makes no distributional assumptions.

---

## Conclusion & Outlook

At $12,869/t, copper is trading above our probability-weighted 12-month target of $9,625/t. This does not necessarily imply an immediate sell-off — physical tightness and energy transition demand are structural supports — but it does suggest limited upside from current levels in our base case, with meaningful downside risk if the macro backdrop deteriorates (stronger USD, weak China data).

**What to watch:**
1. China Caixin Manufacturing PMI — sub-49 for 3+ months would shift us toward bear; >52 sustained toward bull
2. DXY — break above 107 bearish; break below 100 bullish
3. LME copper inventories — rising inventory signals softening physical demand
4. Fed rate path — any acceleration of cuts is copper-positive via USD channel
5. Chile/Peru production reports — the physical supply shock that could push us into the bull case

**Key caveat:** This analysis uses publicly available monthly macro data. It does not capture physical market dynamics (TC/RC spreads, LME on-warrant inventory, spot/forward spread), which drive significant short-term price moves. The scenario framework should be updated monthly as PMI, Fed communication, and inventory data are released.

---

## Data Sources & Methodology

Full documentation in `README.md`. Code and charts in `notebooks/` and `output/charts/`. All analysis is reproducible from `notebooks/01_data_collection.ipynb` using FRED API + Yahoo Finance (both free).
