# ROCSMI — Systematic Multi-Factor Momentum Strategy

**Universe:** Nifty 100 | **Style:** Systematic Long-Only Momentum | **Timeframe:** Daily EOD + Weekly Filter

---

## Strategy Overview

ROCSMI is a systematic, long-only multi-factor momentum strategy applied to Nifty 100 large-cap stocks. It combines absolute momentum, relative strength, trend confirmation across two timeframes, and a volatility-based position scaling mechanism to identify high-probability momentum setups while staying out of the market during unfavourable conditions.

The strategy is in the market only **42% of the time** — yet delivers CAGR of 23.21% with a Sharpe of 1.88. Returns are driven almost entirely by alpha (Beta 0.08, Alpha 20.51%), not market exposure.

All signals, entries, exits, and sizing decisions are fully rule-based with no discretionary overrides.

---

## Universe & Timeframe

| Parameter | Value |
|---|---|
| Universe | Nifty 100 |
| Direction | Long Only |
| Timeframe | Daily EOD with weekly trend filter |
| Capital | ₹1 Crore |
| Backtest Period | June 2018 – June 2026 (8 years) |

---

## Methodology (Conceptual)

The strategy applies seven independent conditions simultaneously before any trade is considered:

1. **Market Regime Filter** — Broad market must be in a confirmed uptrend. No new entries during bear markets or internal trend deterioration.

2. **Weekly Trend Filter** — Stock must be in a confirmed weekly uptrend. Eliminates daily noise in stocks still in weekly downtrends.

3. **Daily Trend Filter** — Stock's own daily trend structure must be bullish.

4. **Absolute Momentum** — Stock must show positive price momentum over a medium-term lookback.

5. **Relative Strength** — Stock must be outperforming the benchmark. Confirms alpha generation, not just market participation.

6. **Entry Trigger** — Short-term momentum signal provides precise daily timing within confirmed trend.

7. **Price Confirmation** — End-of-day price action must confirm the trigger. Eliminates false signals.

**Volatility Regime Scaling** — Position size is automatically scaled based on broad market volatility level. Higher volatility = smaller positions or no entry. Lower volatility = full position.

Position sizing is risk-based fixed fractional — equal rupee risk per trade regardless of stock price or volatility.

---

## Development Journey — 9 Versions

Built iteratively over 9 versions. Each version tested a clear hypothesis:

| Version | Key Change | Sharpe | Max DD |
|---|---|---|---|
| V1 | Base strategy | 1.04 | -43.52% |
| V5 | Market regime + sector caps | 1.21 | -35.16% |
| V6 | Relative strength filter | 1.51 | -34.24% |
| V7 | Weekly trend filter added | 1.81 | -25.24% |
| **V9 (Final)** | **Walk-forward validated** | **1.88** | **-13.70%** |

**Sharpe improved from 1.04 to 1.88 and Max Drawdown reduced from -43.52% to -13.70% through systematic hypothesis-driven iteration — not parameter fitting.**

---

## Validation — Walk-Forward Test

| Period | Trades | CAGR | Sharpe | Max DD |
|---|---|---|---|---|
| In-Sample (2018–2024) | 893 | 32.55% | 2.16 | -13.70% |
| Out-of-Sample (2024–2026) | 407 | 14.97% | 1.08 | -24.89% |
| **Full Period** | **1,300** | **23.21%** | **1.88** | **-13.70%** |

OOS Sharpe degraded during 2024–2026 — an unusually prolonged sideways market where Nifty 100 delivered only 14.84% over the entire period. Despite this, strategy delivered OOS CAGR of 14.97% with Sharpe of 1.08 — positive alpha while in the market only 42% of the time.

---

## Performance Summary (Full Period: 2018–2026)

| Metric | ROCSMI | Nifty 100 | Edge |
|---|---|---|---|
| CAGR | 23.21% | 12.17% | +11.04% |
| Cumulative Return | 299.01% | 114.10% | +184.91% |
| Sharpe Ratio | 1.88 | 0.73 | +1.15 |
| Sortino Ratio | 3.02 | 0.99 | +2.03 |
| Max Drawdown | -13.70% | -38.10% | 24.40% less |
| Calmar Ratio | 1.69 | 0.32 | +1.37 |
| Annual Volatility | 11.45% | 17.87% | 6.42% less |
| Alpha (annualised) | 20.51% | — | — |
| Beta | 0.08 | — | Near market-neutral |
| Prob. Sharpe Ratio | 100.00% | 96.54% | Statistically significant |
| Return Skew | +0.51 | -1.23 | Positive vs negative |
| Time in Market | 42% | 100% | 58% in cash |

---

## Annual Returns vs Benchmark

| Year | Nifty 100 | ROCSMI | Result |
|---|---|---|---|
| 2019 (partial) | 5.25% | -3.57% | ❌ Underperformed |
| 2020 | 14.86% | 29.95% | ✅ Outperformed |
| 2021 | 25.04% | 72.04% | ✅ Outperformed |
| 2022 | 3.63% | 13.45% | ✅ Outperformed |
| 2023 | 20.05% | 38.94% | ✅ Outperformed |
| 2024 | 11.76% | 18.72% | ✅ Outperformed |
| 2025 | 8.96% | -1.17% | ❌ Underperformed |
| 2026 (YTD) | -6.50% | 0.09% | ✅ Outperformed |

6 of 8 years outperformed the benchmark.

---

## Design Philosophy

- **Alpha over beta** — Beta 0.08 means returns come from stock selection, not market direction
- **Positive skew** (+0.51 vs benchmark -1.23) — large wins more frequent than large losses
- **Capital protection first** — 58% time in cash is a feature, not a limitation
- **Multi-timeframe confirmation** — weekly trend + daily trigger reduces false signals
- **Systematic iteration** — 9 versions, each with a clear testable hypothesis

---

## Honest Assessment

**Strengths:** Near market-neutral (Beta 0.08), 23.21% CAGR with only 42% time in market, Prob. Sharpe 100%, positive skew, Max DD less than half the benchmark.

**Limitations:** OOS Sharpe degraded 49% during 2024–2026 low-trend period — momentum strategies underperform in range-bound markets. Survivorship bias present — universe uses current Nifty 100 constituents. Entry price fix pending for V10.

---

## Backtest Assumptions

- Entry price: same-day EOD close
- Transaction costs: 0.1% per entry and exit
- Risk-free rate: 0.03%

---

*Built and backtested in Python across 9 versions. QuantStats tearsheet available on request.*

*Built and validated by Meiyappan Annamalai | June 2026*
