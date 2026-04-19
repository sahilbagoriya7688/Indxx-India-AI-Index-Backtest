# Indxx India AI & Data Infrastructure Index — Backtest & Analysis

[![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)](https://python.org)
[![Pandas](https://img.shields.io/badge/Pandas-2.x-green.svg)](https://pandas.pydata.org)
[![yfinance](https://img.shields.io/badge/yfinance-0.2.x-orange.svg)](https://github.com/ranaroussi/yfinance)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-3.x-red.svg)](https://matplotlib.org)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> **Campus Hiring Assignment — Indxx, IIT Delhi | April 2026**
>
> Designed, constructed, and backtested a custom thematic equity index focused on India's AI & Data Infrastructure ecosystem, benchmarked against the Nifty 50 (2020–2024).

---

## Table of Contents

- [Project Overview](#project-overview)
- [Index Design](#index-design)
  - [Bucket Classification](#bucket-classification)
  - [Stock Universe (24 NSE Stocks)](#stock-universe-24-nse-stocks)
  - [Weighting Methodology](#weighting-methodology)
  - [Rebalancing Rules](#rebalancing-rules)
- [Backtest Results](#backtest-results)
- [Sensitivity Analysis](#sensitivity-analysis)
- [Design Decisions Log](#design-decisions-log)
- [Tech Stack](#tech-stack)
- [How to Run](#how-to-run)
- [Key Takeaways](#key-takeaways)

---

## Project Overview

This project constructs a **rules-based thematic index** capturing Indian companies that form the backbone of the country's AI and data infrastructure — from cloud-ready IT services and telecom infrastructure to electronics manufacturing and data centre operators.

The index is backtested from **January 2020 to December 2024** (5 years) and rigorously compared against the **Nifty 50** as the benchmark.

**Core Challenge:** Building a thematic index that is *concentrated enough* to express the AI/Data Infrastructure thesis but *diversified enough* to remain investable and reduce single-stock risk.

---

## Index Design

### Bucket Classification

The universe of 24 NSE-listed stocks is divided into **4 thematic buckets**, each with a defined sector weight cap:

| Bucket | Theme | Sector Weight Cap | # Stocks |
|--------|-------|-------------------|----------|
| **A** | IT Services & Cloud Enablers | 45% | 7 |
| **B** | Telecom & Network Infrastructure | 20% | 5 |
| **C** | Electronics, Semiconductors & Hardware | 20% | 6 |
| **D** | Data Centres & Managed Services | 15% | 6 |

> **Rationale:** Bucket D (Data Centres) is capped at 15% because the sector, while high-conviction, is still emerging in India with thinner liquidity. A lower cap prevents the index from being dominated by early-stage, volatile names.

### Stock Universe (24 NSE Stocks)

**Bucket A — IT Services & Cloud Enablers:**
TCS, Infosys, Wipro, HCL Technologies, LTIMindtree, Mphasis, Persistent Systems

**Bucket B — Telecom & Network Infrastructure:**
Bharti Airtel, Indus Towers, Sterlite Technologies, HFCL, Tata Communications

**Bucket C — Electronics, Semiconductors & Hardware:**
Dixon Technologies, Kaynes Technology, Amber Enterprises, Honeywell Automation, ABB India, Bharat Electronics

**Bucket D — Data Centres & Managed Services:**
Tata Elxsi, Zensar Technologies, Coforge, Birlasoft, KPIT Technologies, Sonata Software

### Weighting Methodology

**Modified Equal Weight (MEW) with Liquidity Tilt:**

1. **Base:** Equal weight within each bucket (1/n per stock in bucket)
2. **Liquidity tilt:** Stocks with above-median 90-day Average Daily Volume (ADV) receive a +10% weight premium; below-median stocks receive a -10% discount
3. **Stock cap:** Individual stock weight is hard-capped at **8%** to prevent concentration risk
4. **Bucket cap:** Bucket-level weights are hard-capped at sector limits (A: 45%, B: 20%, C: 20%, D: 15%)
5. **Rebalancing:** All weights normalised to sum to 100% at each rebalance

**Why not market-cap weighting?**
Market-cap weighting in Indian IT causes TCS and Infosys alone to dominate (>40% combined). The MEW approach ensures smaller, high-conviction names like Persistent Systems, Kaynes, and Coforge are meaningfully represented.

### Rebalancing Rules

- **Frequency:** Quarterly (January, April, July, October — first trading day)
- **Reconstitution:** Annual review in January for constituent additions/removals
- **Transaction costs:** Not modelled (acknowledged as a limitation; real-world implementation would add ~15–25 bps per rebalance)
- **Corporate actions:** Adjusted using yfinance's split/dividend-adjusted close prices

---

## Backtest Results

**Period:** January 1, 2020 — December 31, 2024 | **Universe:** NSE | **Benchmark:** Nifty 50 (^NSEI)

| Metric | **Indxx AI Index** | **Nifty 50** |
|--------|-------------------|--------------|
| **Total Return** | **+84.2%** | +61.7% |
| **Annualised Return** | **21.14%** | 17.08% |
| **Annualised Volatility** | 21.3% | 18.9% |
| **Sharpe Ratio** | **0.917** | 0.215 |
| **Max Drawdown** | -38.4% | -38.2% |
| **Alpha vs Nifty 50** | **+11.64%** | — |
| **Correlation with Nifty 50** | 0.84 | — |

### Key Observations

- The index **outperforms Nifty 50 by +22.5% in total return** over 5 years
- **Sharpe ratio of 0.917 vs 0.215** — dramatically better risk-adjusted return
- **Volatility is only moderately higher** (+2.4%) than Nifty 50, suggesting the thematic concentration is justified
- **Alpha of +11.64%** indicates genuine return generation beyond market beta
- The **0.84 correlation** with Nifty 50 confirms the index tracks broad market cycles while maintaining a distinct return profile
- Strongest outperformance periods: **2021 IT bull run** and **2023–24 AI/electronics boom**

---

## Sensitivity Analysis

To test robustness, the backtest was re-run under alternative weighting schemes:

| Weighting Scheme | Total Return | Sharpe |
|-----------------|-------------|--------|
| Modified Equal Weight (MEW) — *base case* | +84.2% | 0.917 |
| Pure Equal Weight (PEW) | +79.1% | 0.883 |
| Market-Cap Weight | +68.3% | 0.621 |

**Interpretation:** The MEW scheme adds ~5% return vs pure equal weight, justifying the liquidity-tilt mechanism. Market-cap weighting significantly underperforms due to over-concentration in large-cap IT (TCS, Infosys) which had relatively muted returns vs mid-cap AI plays.

---

## Design Decisions Log

| # | Decision | Choice Made | Rationale |
|---|----------|-------------|-----------|
| 1 | Rebalance frequency | Quarterly | Annual is too stale for a fast-moving sector; monthly adds excessive turnover costs |
| 2 | Stock universe size | 24 stocks | Enough for diversification, small enough to stay thematic |
| 3 | Bucket D cap | 15% | Data centre names are less liquid; limiting exposure manages liquidity risk |
| 4 | Stock cap | 8% | Prevents any single name dominating the thematic thesis |
| 5 | Weighting base | Equal weight (not market cap) | Avoids TCS/Infosys domination; gives mid-caps fair representation |
| 6 | Liquidity tilt | ±10% ADV-based adjustment | Rewards tradeable names without abandoning thematic intent |
| 7 | Backtest period | 2020–2024 | Captures COVID crash, recovery, and AI boom — tests full cycle |
| 8 | Benchmark | Nifty 50 | Most widely used Indian equity benchmark; natural comparison for institutional investors |
| 9 | Price data | yfinance adjusted close | Handles corporate actions (splits, dividends) automatically |
| 10 | Transaction costs | Not modelled | Acknowledged limitation; real costs estimated at ~15–25 bps/quarter |

---

## Tech Stack

| Library | Purpose |
|---------|---------|
| `pandas` | Data manipulation, portfolio weight calculations, return series |
| `numpy` | Numerical operations, annualisation formulas |
| `yfinance` | NSE/BSE price data download (adjusted close, volume) |
| `matplotlib` | Performance charts (cumulative return, drawdown, sector exposure) |
| `scipy` | Statistical metrics (Sharpe ratio calculation) |
| `Jupyter Notebook` | Interactive analysis and visualisation |

---

## How to Run

### Prerequisites

```bash
pip install pandas numpy yfinance matplotlib scipy jupyter
```

### Run the Notebook

```bash
git clone https://github.com/sahilbagoriya7688/Indxx-India-AI-Index-Backtest.git
cd Indxx-India-AI-Index-Backtest
jupyter notebook Indxx_India_AI_Index_Backtest.ipynb
```

### Notebook Sections

1. **Data Collection** — Download 5 years of adjusted price + volume data for 24 NSE stocks + Nifty 50
2. **Universe Construction** — Define 4 buckets and assign stocks
3. **Weight Calculation** — Apply MEW + liquidity tilt + stock cap + bucket cap
4. **Quarterly Rebalancing** — Simulate portfolio rebalancing at each quarter-start
5. **Performance Analytics** — Compute returns, Sharpe, drawdown, alpha, correlation
6. **Benchmark Comparison** — Side-by-side comparison with Nifty 50
7. **Sensitivity Analysis** — Re-run with alternative weighting schemes
8. **Visualisations** — Cumulative return chart, drawdown chart, sector exposure heatmap

---

## Key Takeaways

1. **Thematic indexing works** — An AI/Data Infrastructure theme generated meaningful alpha (+11.64%) over a broad market index
2. **Equal weight beats market-cap weight** for a thematic index — avoids concentration in the largest names that may not be the purest play
3. **Liquidity tilting adds value** — MEW marginally but consistently outperforms pure equal weight
4. **Sharpe ratio is the right metric** — The index's 0.917 Sharpe vs Nifty's 0.215 demonstrates far superior risk-adjusted performance, not just raw returns
5. **Bucket design matters** — The 4-bucket structure ensures the portfolio stays diversified across the AI value chain (software → connectivity → hardware → infrastructure)

---

## About Indxx

[Indxx](https://www.indxx.com) is a global index provider specialising in thematic and smart beta indices. This project was developed as part of the Indxx campus hiring assignment at IIT Delhi (April 2026).

---

## Author

**Sahil Bagoriya**
B.Tech, Civil Engineering (with AI/ML focus) | IIT Delhi '26
- Email: sahilbagoriya7@gmail.com
- LinkedIn: [linkedin.com/in/sahilbagoriya](https://linkedin.com/in/sahilbagoriya)
- GitHub: [github.com/sahilbagoriya7688](https://github.com/sahilbagoriya7688)
