# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2401` -> Calibrated `0.2401` (Brier Skill Score: `0.0394`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.73 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.962 | PASS |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.63 ; OOS: 3.42 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 38.55% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 38.55% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.40 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -18.8% ; DD: 19.3% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0394 ; SR Lift: +0.01 ; Sortino Lift: +0.06 ; CAGR Lift: +5.1% ; DD Red: -5.4% | PASS |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.74 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.964 | PASS |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.70 ; OOS: 3.46 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 36.37% | PASS |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 36.37% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.39 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -18.9% ; DD: 19.4% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0394 ; SR Lift: +0.06 ; Sortino Lift: +0.09 ; CAGR Lift: +9.7% ; DD Red: -5.4% | PASS |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 806.06 | 56.11 | 1.37 | 0.916 | 1.17 | 33.18 | 28.1 | 96 | 51.0 | 3.33 | 1.51 |
| ML (SMH Bull Core + Swing) | 918.25 | 59.84 | 1.4 | 0.926 | 1.23 | 38.55 | 27.7 | 96 | 47.9 | 3.42 | 1.57 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 359.05 | 36.07 | 0.99 | 0.704 | 0.83 | 38.63 | 29.8 | 89 | 52.8 | 2.75 | 1.16 |
| `Baseline (Adaptive `L_t`)` | 632.51 | 49.54 | 1.33 | 0.901 | 1.15 | 30.96 | 28.1 | 95 | 50.5 | 3.37 | 1.48 |
| ML (LightGBM + Platt) | 810.79 | 56.27 | 1.39 | 0.925 | 1.24 | 36.37 | 27.7 | 95 | 47.4 | 3.46 | 1.58 |
| Pure Pre-2022 Semi (Cash Swing) | 289.54 | 31.63 | 0.95 | 0.673 | 0.81 | 35.62 | 29.8 | 90 | 52.2 | 2.76 | 1.14 |
| Baseline (Fixed 20d) | 641.91 | 49.93 | 1.29 | 0.886 | 1.14 | 34.91 | 27.7 | 103 | 45.6 | 3.51 | 1.52 |
| SMH Buy & Hold | 199.37 | 24.81 | 0.67 | 0.432 | 0.67 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 145.79 | 19.93 | 0.56 | 0.338 | 0.55 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 94.59 | 14.4 | 0.5 | 0.292 | 0.48 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 73.12 | 11.73 | 0.44 | 0.244 | 0.43 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 88.26 | 13.64 | 0.48 | 0.272 | 0.47 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 33.35 | 5.99 | 0.23 | 0.122 | 0.22 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 63.44 | 10.44 | 0.45 | 0.255 | 0.45 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 18.89 | 3.56 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -19.57 | -19.64 | -2.71 | 0.0 | -0.84 | 19.79 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -18.84 | -18.91 | -2.57 | 0.0 | -0.8 | 19.3 | 89.6 | 17 | 0.0 | 0.0 | -0.6 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -20.13 | -20.21 | -2.65 | 0.0 | -0.82 | 20.36 | 89.6 | 14 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -19.37 | -19.44 | -2.73 | 0.0 | -0.84 | 19.6 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -18.94 | -19.01 | -2.59 | 0.0 | -0.81 | 19.4 | 89.6 | 17 | 0.0 | 0.0 | -0.6 |
| Pure Pre-2022 Semi (Cash Swing) | -19.94 | -20.01 | -2.66 | 0.0 | -0.82 | 20.16 | 89.6 | 14 | 0.0 | 0.0 | -0.68 |
| Baseline (Fixed 20d) | -14.72 | -14.77 | -2.44 | 0.0 | -0.79 | 14.96 | 88.8 | 13 | 0.0 | 0.0 | -0.56 |
| SMH Buy & Hold | -34.97 | -35.08 | -0.89 | 0.0 | -0.9 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | -36.35 | -36.47 | -0.91 | 0.0 | -0.92 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | -30.28 | -30.38 | -1.0 | 0.0 | -1.03 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | -33.22 | -33.33 | -1.21 | 0.0 | -1.23 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | -36.62 | -36.74 | -1.24 | 0.0 | -1.28 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | -34.91 | -35.02 | -1.04 | 0.0 | -1.06 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | -18.65 | -18.71 | -0.88 | 0.0 | -0.91 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 3.53 | 3.55 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 5. View B — Modern AI Cycle (`2023–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 1026.37 | 84.54 | 1.72 | 0.958 | 1.6 | 33.18 | 12.6 | 81 | 60.5 | 3.58 | 1.91 |
| ML (SMH Bull Core + Swing) | 1154.5 | 89.64 | 1.73 | 0.962 | 1.66 | 38.55 | 12.0 | 79 | 58.2 | 3.63 | 2.04 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 474.7 | 55.65 | 1.3 | 0.816 | 1.2 | 38.63 | 14.8 | 75 | 62.7 | 3.14 | 1.5 |
| `Baseline (Adaptive `L_t`)` | 808.36 | 74.76 | 1.68 | 0.952 | 1.6 | 30.96 | 12.6 | 80 | 60.0 | 3.69 | 1.88 |
| ML (LightGBM + Platt) | 1023.46 | 84.42 | 1.74 | 0.964 | 1.69 | 36.37 | 12.0 | 78 | 57.7 | 3.7 | 2.06 |
| Pure Pre-2022 Semi (Cash Swing) | 386.46 | 49.22 | 1.27 | 0.802 | 1.19 | 35.62 | 14.8 | 76 | 61.8 | 3.22 | 1.47 |
| Baseline (Fixed 20d) | 769.81 | 72.86 | 1.59 | 0.931 | 1.53 | 34.91 | 12.2 | 90 | 52.2 | 3.77 | 1.82 |
| SMH Buy & Hold | 363.89 | 47.44 | 1.11 | 0.709 | 1.1 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 289.96 | 41.1 | 0.96 | 0.597 | 0.94 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 181.79 | 29.97 | 1.03 | 0.649 | 0.98 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 161.01 | 27.47 | 1.09 | 0.69 | 1.06 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 196.91 | 31.7 | 1.08 | 0.684 | 1.05 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 104.44 | 19.83 | 0.68 | 0.38 | 0.67 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 101.74 | 19.43 | 1.0 | 0.626 | 0.98 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 14.82 | 3.56 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -19.37% | -19.44% | 9.1% | -2.73 | -0.84 | -19.60% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +38.78% | +39.14% | 20.3% | 1.56 | 1.57 | -20.15% | 6.0% | 24 | 70.8% | 3.47 | +1.04R |
| 2024 | +86.40% | +86.40% | 32.4% | 1.98 | 2.09 | -22.01% | 7.5% | 22 | 63.6% | 5.06 | +1.25R |
| 2025 | +76.62% | +77.42% | 32.2% | 1.84 | 1.58 | -16.39% | 20.4% | 16 | 50.0% | 9.77 | +5.31R |
| 2026 | +92.19% | +96.35% | 48.9% | 1.56 | 1.43 | -30.96% | 16.4% | 18 | 50.0% | 1.48 | +0.71R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -18.94% | -19.01% | 9.4% | -2.59 | -0.81 | -19.40% | 89.6% | 17 | 0.0% | 0.00 | -0.60R |
| 2023 | +43.72% | +44.14% | 20.5% | 1.72 | 1.77 | -19.43% | 6.0% | 25 | 68.0% | 4.12 | +0.89R |
| 2024 | +84.75% | +84.75% | 31.4% | 2.01 | 2.13 | -23.58% | 7.5% | 22 | 59.1% | 5.18 | +1.18R |
| 2025 | +132.98% | +134.56% | 35.1% | 2.51 | 2.41 | -18.76% | 20.4% | 12 | 58.3% | 33.22 | +8.39R |
| 2026 | +75.29% | +78.55% | 54.4% | 1.28 | 1.20 | -36.37% | 14.3% | 19 | 42.1% | 1.15 | +0.62R |
