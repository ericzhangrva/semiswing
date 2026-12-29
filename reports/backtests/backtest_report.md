# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2389` -> Calibrated `0.2389` (Brier Skill Score: `0.0444`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.34 | FAIL |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.840 | FAIL |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 2.86 ; OOS: 2.67 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 45.36% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 45.36% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.04 | FAIL |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -21.1% ; DD: 21.3% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0444 ; SR Lift: +0.00 ; Sortino Lift: +0.01 ; CAGR Lift: +1.0% ; DD Red: -8.3% | FAIL |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.48 | FAIL |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.899 | FAIL |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 2.78 ; OOS: 2.61 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 39.88% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 39.88% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.18 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -17.9% ; DD: 18.1% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0444 ; SR Lift: -0.02 ; Sortino Lift: -0.01 ; CAGR Lift: -0.4% ; DD Red: -7.5% | FAIL |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 432.85 | 40.04 | 1.03 | 0.738 | 1.05 | 37.02 | 28.5 | 103 | 48.5 | 2.75 | 1.21 |
| ML (SMH Bull Core + Swing) | 451.69 | 41.02 | 1.04 | 0.743 | 1.06 | 45.36 | 28.1 | 105 | 45.7 | 2.67 | 1.24 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 249.34 | 28.63 | 0.82 | 0.566 | 0.82 | 38.24 | 30.6 | 92 | 48.9 | 2.9 | 1.1 |
| `Baseline (Adaptive `L_t`)` | 542.43 | 45.41 | 1.19 | 0.837 | 1.23 | 32.41 | 28.5 | 106 | 48.1 | 2.77 | 1.19 |
| ML (LightGBM + Platt) | 543.07 | 45.44 | 1.18 | 0.833 | 1.22 | 39.88 | 28.1 | 108 | 45.4 | 2.61 | 1.22 |
| Pure Pre-2022 Semi (Cash Swing) | 276.15 | 30.56 | 0.94 | 0.665 | 0.98 | 31.27 | 30.6 | 92 | 47.8 | 2.89 | 1.09 |
| Baseline (Fixed 20d) | 678.49 | 51.14 | 1.34 | 0.907 | 1.42 | 27.04 | 27.6 | 106 | 47.2 | 3.87 | 1.22 |
| SMH Buy & Hold | 190.29 | 23.92 | 0.64 | 0.407 | 0.64 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 137.5 | 19.02 | 0.53 | 0.315 | 0.52 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 93.09 | 14.16 | 0.48 | 0.273 | 0.46 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 73.48 | 11.73 | 0.42 | 0.231 | 0.41 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 87.25 | 13.46 | 0.45 | 0.255 | 0.44 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 32.92 | 5.89 | 0.21 | 0.114 | 0.2 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 64.65 | 10.56 | 0.43 | 0.241 | 0.43 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.88 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -21.9 | -21.98 | -2.71 | 0.0 | -2.13 | 22.15 | 89.6 | 15 | 0.0 | 0.0 | -0.6 |
| ML (SMH Bull Core + Swing) | -21.05 | -21.12 | -2.55 | 0.0 | -2.01 | 21.26 | 89.6 | 15 | 0.0 | 0.0 | -0.64 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -22.8 | -22.88 | -2.86 | 0.0 | -2.25 | 23.05 | 89.6 | 14 | 0.0 | 0.0 | -0.67 |
| `Baseline (Adaptive `L_t`)` | -18.8 | -18.87 | -2.61 | 0.0 | -2.02 | 19.07 | 89.6 | 15 | 0.0 | 0.0 | -0.6 |
| ML (LightGBM + Platt) | -17.89 | -17.95 | -2.38 | 0.0 | -1.86 | 18.11 | 89.6 | 15 | 0.0 | 0.0 | -0.64 |
| Pure Pre-2022 Semi (Cash Swing) | -19.74 | -19.81 | -2.78 | 0.0 | -2.14 | 20.0 | 89.6 | 14 | 0.0 | 0.0 | -0.67 |
| Baseline (Fixed 20d) | -15.89 | -15.94 | -2.56 | 0.0 | -2.02 | 16.16 | 88.8 | 14 | 0.0 | 0.0 | -0.55 |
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
| Baseline (SMH Bull Core + Swing) | 582.13 | 62.15 | 1.34 | 0.841 | 1.33 | 37.02 | 13.2 | 88 | 56.8 | 2.98 | 1.51 |
| ML (SMH Bull Core + Swing) | 598.64 | 63.13 | 1.34 | 0.84 | 1.34 | 45.36 | 12.7 | 90 | 53.3 | 2.86 | 1.55 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 352.45 | 46.23 | 1.12 | 0.715 | 1.1 | 38.24 | 15.8 | 78 | 57.7 | 3.44 | 1.42 |
| `Baseline (Adaptive `L_t`)` | 691.06 | 68.31 | 1.5 | 0.905 | 1.51 | 32.41 | 13.2 | 91 | 56.0 | 2.97 | 1.49 |
| ML (LightGBM + Platt) | 683.0 | 67.88 | 1.48 | 0.899 | 1.5 | 39.88 | 12.7 | 93 | 52.7 | 2.78 | 1.52 |
| Pure Pre-2022 Semi (Cash Swing) | 368.57 | 47.53 | 1.25 | 0.794 | 1.29 | 31.27 | 15.8 | 78 | 56.4 | 3.41 | 1.4 |
| Baseline (Fixed 20d) | 825.35 | 75.09 | 1.65 | 0.947 | 1.7 | 27.04 | 12.3 | 92 | 54.3 | 4.19 | 1.49 |
| SMH Buy & Hold | 349.83 | 46.02 | 1.06 | 0.675 | 1.05 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 276.81 | 39.65 | 0.91 | 0.56 | 0.89 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 179.62 | 29.55 | 0.98 | 0.613 | 0.93 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 161.55 | 27.39 | 1.04 | 0.657 | 1.01 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 195.31 | 31.34 | 1.03 | 0.651 | 1.0 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 103.77 | 19.63 | 0.64 | 0.349 | 0.63 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 103.24 | 19.55 | 0.94 | 0.585 | 0.93 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.43 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -18.80% | -18.87% | 8.7% | -2.61 | -2.02 | -19.07% | 89.6% | 15 | 0.0% | 0.00 | -0.60R |
| 2023 | +40.93% | +41.32% | 19.8% | 1.60 | 1.65 | -18.89% | 6.0% | 24 | 70.8% | 3.23 | +0.86R |
| 2024 | +85.26% | +85.26% | 33.4% | 1.87 | 2.02 | -22.49% | 7.9% | 25 | 56.0% | 3.70 | +1.18R |
| 2025 | +63.84% | +64.49% | 36.3% | 1.45 | 1.44 | -18.04% | 20.8% | 23 | 52.2% | 6.55 | +3.28R |
| 2026 | +83.17% | +84.51% | 49.6% | 1.41 | 1.39 | -32.41% | 18.1% | 19 | 42.1% | 1.17 | +0.53R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -17.89% | -17.95% | 9.0% | -2.38 | -1.86 | -18.11% | 89.6% | 15 | 0.0% | 0.00 | -0.64R |
| 2023 | +48.58% | +49.05% | 20.0% | 1.85 | 1.99 | -17.17% | 6.0% | 25 | 68.0% | 4.09 | +0.78R |
| 2024 | +80.66% | +80.66% | 31.5% | 1.88 | 2.05 | -22.73% | 7.9% | 25 | 60.0% | 3.89 | +1.21R |
| 2025 | +92.07% | +93.08% | 36.6% | 1.88 | 1.93 | -21.31% | 20.8% | 19 | 47.4% | 12.87 | +4.75R |
| 2026 | +48.82% | +49.53% | 51.5% | 0.97 | 0.96 | -39.88% | 16.1% | 24 | 33.3% | 0.73 | +0.07R |
