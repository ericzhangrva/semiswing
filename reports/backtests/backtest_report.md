# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2392` -> Calibrated `0.2392` (Brier Skill Score: `0.0433`)

## 1. Visual Benchmark Comparison Charts (`S&P 500`, `QQQ`, `VGT`, `SMH`, `SOXX`, `AIQ`, `IGV`, `T-Bills`)

### 1.1 Full Out-of-Sample Growth of `$10,000` (`2022–2026`, Includes 2022 Bear Market)
![Full OOS Equity Curve](charts/equity_2022_2026.png)

### 1.2 Modern AI Cycle Growth of `$10,000` (`2023–2026`, Rebased Jan 1, 2023)
![Modern AI Cycle Equity Curve](charts/equity_2023_2026_ai_era.png)

### 1.3 Underwater Drawdown Comparison (`2022–2026`)
![Underwater Drawdowns](charts/drawdown_comparison.png)

### 1.4 Calendar Year Returns & Risk-Return Efficiency (`2022–2026`)
![Annual Returns and Risk-Return Scatter](charts/annual_returns_and_risk_scatter.png)

## 2. Institutional Validation Gates (§9)

### 2.1 SMH Bull Core + Swing Mode (Active Secular Bull Core Sweep)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.62 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.940 | FAIL |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.11 ; OOS: 2.94 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 43.53% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 43.53% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.30 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -20.8% ; DD: 21.0% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0433 ; SR Lift: -0.02 ; Sortino Lift: +0.01 ; CAGR Lift: +0.0% ; DD Red: +0.1% | FAIL |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.62 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.941 | FAIL |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.22 ; OOS: 3.01 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 41.68% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 41.68% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.29 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -20.9% ; DD: 21.1% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0433 ; SR Lift: +0.04 ; Sortino Lift: +0.07 ; CAGR Lift: +5.9% ; DD Red: -0.0% | PASS |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 819.85 | 56.42 | 1.31 | 0.894 | 1.35 | 43.66 | 27.8 | 98 | 49.0 | 2.77 | 1.57 |
| ML (SMH Bull Core + Swing) | 819.27 | 56.4 | 1.3 | 0.89 | 1.35 | 43.53 | 27.8 | 99 | 45.5 | 2.94 | 1.6 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 288.2 | 31.45 | 0.88 | 0.618 | 0.88 | 39.24 | 30.2 | 95 | 54.7 | 2.25 | 1.0 |
| `Baseline (Adaptive `L_t`)` | 624.76 | 49.08 | 1.25 | 0.867 | 1.31 | 41.65 | 27.8 | 97 | 48.5 | 2.78 | 1.54 |
| ML (LightGBM + Platt) | 723.4 | 52.96 | 1.29 | 0.886 | 1.37 | 41.68 | 27.8 | 99 | 45.5 | 3.01 | 1.6 |
| Pure Pre-2022 Semi (Cash Swing) | 196.89 | 24.53 | 0.76 | 0.512 | 0.78 | 36.28 | 30.2 | 98 | 53.1 | 2.21 | 0.95 |
| Baseline (Fixed 20d) | 627.93 | 49.21 | 1.26 | 0.871 | 1.32 | 34.9 | 27.8 | 104 | 44.2 | 3.46 | 1.49 |
| SMH Buy & Hold | 194.46 | 24.32 | 0.65 | 0.414 | 0.64 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 141.5 | 19.45 | 0.54 | 0.322 | 0.53 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 94.99 | 14.41 | 0.48 | 0.279 | 0.47 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 75.09 | 11.96 | 0.43 | 0.237 | 0.41 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 90.13 | 13.83 | 0.46 | 0.264 | 0.45 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 33.54 | 6.0 | 0.21 | 0.115 | 0.21 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 65.55 | 10.7 | 0.44 | 0.245 | 0.43 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.84 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -20.69 | -20.76 | -2.7 | 0.0 | -2.13 | 20.95 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -20.78 | -20.86 | -2.49 | 0.0 | -1.96 | 21.0 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -20.34 | -20.42 | -2.57 | 0.0 | -2.02 | 20.6 | 89.6 | 13 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -20.5 | -20.57 | -2.72 | 0.0 | -2.14 | 20.76 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -20.91 | -20.98 | -2.51 | 0.0 | -1.98 | 21.12 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (Cash Swing) | -20.18 | -20.26 | -2.58 | 0.0 | -2.03 | 20.45 | 89.6 | 13 | 0.0 | 0.0 | -0.68 |
| Baseline (Fixed 20d) | -15.72 | -15.78 | -2.41 | 0.0 | -1.94 | 16.0 | 88.8 | 13 | 0.0 | 0.0 | -0.56 |
| SMH Buy & Hold | -34.97 | -35.08 | -0.85 | 0.0 | -0.87 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | -36.35 | -36.47 | -0.88 | 0.0 | -0.89 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | -30.28 | -30.38 | -0.96 | 0.0 | -0.98 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | -33.22 | -33.33 | -1.17 | 0.0 | -1.19 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | -36.62 | -36.74 | -1.2 | 0.0 | -1.24 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | -34.91 | -35.02 | -1.0 | 0.0 | -1.02 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | -18.65 | -18.71 | -0.82 | 0.0 | -0.85 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 2.03 | 2.04 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 5. View B — Modern AI Cycle (`2023–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 1059.61 | 85.56 | 1.64 | 0.942 | 1.64 | 43.66 | 12.3 | 83 | 57.8 | 2.92 | 1.96 |
| ML (SMH Bull Core + Swing) | 1060.27 | 85.58 | 1.62 | 0.94 | 1.65 | 43.53 | 12.3 | 82 | 54.9 | 3.11 | 2.06 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 387.26 | 49.1 | 1.17 | 0.743 | 1.14 | 39.24 | 15.3 | 82 | 63.4 | 2.54 | 1.27 |
| `Baseline (Adaptive `L_t`)` | 811.46 | 74.62 | 1.58 | 0.929 | 1.62 | 41.65 | 12.3 | 82 | 57.3 | 2.97 | 1.94 |
| ML (LightGBM + Platt) | 940.86 | 80.57 | 1.62 | 0.941 | 1.69 | 41.68 | 12.3 | 82 | 54.9 | 3.22 | 2.06 |
| Pure Pre-2022 Semi (Cash Swing) | 271.9 | 39.28 | 1.05 | 0.664 | 1.07 | 36.28 | 15.3 | 85 | 61.2 | 2.58 | 1.2 |
| Baseline (Fixed 20d) | 763.54 | 72.26 | 1.55 | 0.92 | 1.59 | 34.9 | 12.5 | 91 | 50.5 | 3.72 | 1.79 |
| SMH Buy & Hold | 356.28 | 46.65 | 1.08 | 0.682 | 1.06 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 283.17 | 40.33 | 0.92 | 0.569 | 0.9 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 182.37 | 29.93 | 0.99 | 0.621 | 0.94 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 163.98 | 27.74 | 1.05 | 0.665 | 1.02 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 199.86 | 31.92 | 1.05 | 0.662 | 1.01 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 104.73 | 19.81 | 0.65 | 0.353 | 0.64 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 104.36 | 19.76 | 0.95 | 0.593 | 0.94 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.39 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -20.50% | -20.57% | 9.1% | -2.72 | -2.14 | -20.76% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +39.21% | +39.58% | 20.3% | 1.50 | 1.53 | -20.05% | 6.0% | 24 | 70.8% | 3.47 | +1.04R |
| 2024 | +86.93% | +86.93% | 32.4% | 1.95 | 2.15 | -21.93% | 7.5% | 22 | 63.6% | 5.06 | +1.25R |
| 2025 | +77.51% | +78.33% | 32.2% | 1.84 | 1.86 | -16.08% | 20.4% | 16 | 50.0% | 9.89 | +5.33R |
| 2026 | +90.72% | +93.23% | 54.6% | 1.41 | 1.43 | -41.65% | 15.4% | 20 | 40.0% | 1.28 | +1.06R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -20.91% | -20.98% | 10.0% | -2.51 | -1.98 | -21.12% | 89.6% | 17 | 0.0% | 0.00 | -0.62R |
| 2023 | +45.41% | +45.85% | 20.7% | 1.69 | 1.78 | -19.82% | 6.0% | 25 | 68.0% | 4.10 | +0.89R |
| 2024 | +83.42% | +83.42% | 32.4% | 1.89 | 2.09 | -24.14% | 7.5% | 24 | 54.2% | 4.25 | +1.02R |
| 2025 | +129.29% | +130.82% | 36.0% | 2.40 | 2.60 | -19.29% | 20.4% | 12 | 58.3% | 32.21 | +8.40R |
| 2026 | +64.37% | +66.04% | 55.9% | 1.12 | 1.14 | -41.68% | 15.4% | 21 | 38.1% | 0.89 | +1.02R |
