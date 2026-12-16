# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2408` -> Calibrated `0.2408` (Brier Skill Score: `0.0369`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.66 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.949 | FAIL |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.41 ; OOS: 3.21 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 38.37% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 38.37% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.33 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -21.6% ; DD: 21.8% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0369 ; SR Lift: +0.03 ; Sortino Lift: +0.08 ; CAGR Lift: +8.9% ; DD Red: -5.2% | PASS |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.67 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.951 | PASS |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.47 ; OOS: 3.24 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 35.94% | PASS |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 35.94% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.32 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -21.7% ; DD: 21.9% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0369 ; SR Lift: +0.08 ; Sortino Lift: +0.11 ; CAGR Lift: +13.4% ; DD Red: -5.0% | PASS |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 712.34 | 52.86 | 1.3 | 0.887 | 1.33 | 33.17 | 27.9 | 98 | 51.0 | 3.13 | 1.44 |
| ML (SMH Bull Core + Swing) | 869.51 | 58.43 | 1.33 | 0.901 | 1.4 | 38.37 | 27.9 | 98 | 46.9 | 3.21 | 1.52 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 355.37 | 35.95 | 0.98 | 0.69 | 0.97 | 38.63 | 29.7 | 89 | 52.8 | 2.75 | 1.16 |
| `Baseline (Adaptive `L_t`)` | 562.74 | 46.68 | 1.25 | 0.868 | 1.31 | 30.95 | 27.9 | 97 | 50.5 | 3.15 | 1.41 |
| ML (LightGBM + Platt) | 777.46 | 55.26 | 1.32 | 0.901 | 1.41 | 35.94 | 27.9 | 97 | 47.4 | 3.24 | 1.54 |
| Pure Pre-2022 Semi (Cash Swing) | 288.91 | 31.67 | 0.94 | 0.66 | 0.96 | 35.6 | 29.7 | 90 | 52.2 | 2.76 | 1.14 |
| Baseline (Fixed 20d) | 452.38 | 41.37 | 1.09 | 0.777 | 1.14 | 41.68 | 27.5 | 108 | 44.4 | 2.42 | 1.38 |
| SMH Buy & Hold | 181.4 | 23.32 | 0.63 | 0.395 | 0.62 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 131.55 | 18.54 | 0.52 | 0.307 | 0.51 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 82.01 | 12.9 | 0.44 | 0.243 | 0.42 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 64.12 | 10.56 | 0.37 | 0.202 | 0.36 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 76.98 | 12.26 | 0.41 | 0.228 | 0.4 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 24.81 | 4.59 | 0.16 | 0.096 | 0.16 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 55.65 | 9.38 | 0.37 | 0.2 | 0.37 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.71 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -20.68 | -20.76 | -2.64 | 0.0 | -2.08 | 20.94 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -21.62 | -21.7 | -2.58 | 0.0 | -2.01 | 21.83 | 89.6 | 17 | 0.0 | 0.0 | -0.65 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -21.07 | -21.14 | -2.63 | 0.0 | -2.07 | 21.33 | 89.6 | 14 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -20.49 | -20.56 | -2.65 | 0.0 | -2.08 | 20.75 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -21.71 | -21.79 | -2.6 | 0.0 | -2.02 | 21.92 | 89.6 | 17 | 0.0 | 0.0 | -0.65 |
| Pure Pre-2022 Semi (Cash Swing) | -20.88 | -20.95 | -2.64 | 0.0 | -2.06 | 21.14 | 89.6 | 14 | 0.0 | 0.0 | -0.68 |
| Baseline (Fixed 20d) | -16.9 | -16.96 | -2.53 | 0.0 | -2.0 | 17.17 | 88.8 | 13 | 0.0 | 0.0 | -0.6 |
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
| Baseline (SMH Bull Core + Swing) | 924.0 | 80.46 | 1.63 | 0.94 | 1.64 | 33.17 | 12.3 | 83 | 60.2 | 3.37 | 1.82 |
| ML (SMH Bull Core + Swing) | 1136.77 | 89.32 | 1.66 | 0.949 | 1.72 | 38.37 | 12.3 | 81 | 56.8 | 3.41 | 1.97 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 476.83 | 56.0 | 1.28 | 0.803 | 1.25 | 38.63 | 14.5 | 75 | 62.7 | 3.14 | 1.5 |
| `Baseline (Adaptive `L_t`)` | 733.41 | 71.27 | 1.59 | 0.933 | 1.64 | 30.95 | 12.3 | 82 | 59.8 | 3.45 | 1.79 |
| ML (LightGBM + Platt) | 1020.58 | 84.64 | 1.67 | 0.951 | 1.75 | 35.94 | 12.3 | 80 | 57.5 | 3.47 | 2.01 |
| Pure Pre-2022 Semi (Cash Swing) | 391.45 | 49.79 | 1.25 | 0.79 | 1.27 | 35.6 | 14.5 | 76 | 61.8 | 3.21 | 1.47 |
| Baseline (Fixed 20d) | 564.57 | 61.71 | 1.37 | 0.854 | 1.41 | 41.68 | 12.0 | 95 | 50.5 | 2.57 | 1.65 |
| SMH Buy & Hold | 336.05 | 45.31 | 1.05 | 0.665 | 1.03 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 267.38 | 39.13 | 0.9 | 0.552 | 0.88 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 163.58 | 27.88 | 0.93 | 0.572 | 0.88 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 147.43 | 25.85 | 0.98 | 0.612 | 0.95 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 179.12 | 29.76 | 0.98 | 0.613 | 0.95 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 91.35 | 17.9 | 0.59 | 0.308 | 0.58 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 92.13 | 18.02 | 0.86 | 0.518 | 0.84 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.27 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -20.49% | -20.56% | 9.3% | -2.65 | -2.08 | -20.75% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +42.19% | +42.59% | 21.4% | 1.53 | 1.67 | -20.60% | 6.0% | 24 | 75.0% | 3.61 | +1.05R |
| 2024 | +64.23% | +64.23% | 31.2% | 1.59 | 1.71 | -21.93% | 7.5% | 24 | 58.3% | 3.09 | +0.98R |
| 2025 | +80.56% | +81.42% | 32.4% | 1.89 | 1.92 | -17.77% | 20.4% | 16 | 50.0% | 9.54 | +5.31R |
| 2026 | +92.28% | +98.10% | 49.1% | 1.57 | 1.55 | -30.95% | 15.4% | 18 | 50.0% | 1.48 | +0.71R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -21.71% | -21.79% | 10.1% | -2.60 | -2.02 | -21.92% | 89.6% | 17 | 0.0% | 0.00 | -0.65R |
| 2023 | +46.05% | +46.49% | 21.5% | 1.66 | 1.82 | -20.00% | 6.0% | 25 | 72.0% | 4.14 | +0.88R |
| 2024 | +74.08% | +74.08% | 33.3% | 1.69 | 1.86 | -23.42% | 7.5% | 25 | 48.0% | 2.75 | +0.99R |
| 2025 | +139.90% | +141.58% | 37.6% | 2.44 | 2.68 | -21.25% | 20.4% | 12 | 58.3% | 31.57 | +8.39R |
| 2026 | +77.62% | +82.33% | 55.2% | 1.30 | 1.29 | -35.94% | 15.4% | 18 | 50.0% | 1.15 | +0.71R |
