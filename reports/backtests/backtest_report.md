# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2399` -> Calibrated `0.2399` (Brier Skill Score: `0.0404`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.67 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.952 | PASS |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.09 ; OOS: 2.92 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 45.81% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 45.81% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.34 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -20.9% ; DD: 21.2% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0404 ; SR Lift: -0.12 ; Sortino Lift: -0.12 ; CAGR Lift: -6.8% ; DD Red: -12.9% | FAIL |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.67 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.951 | PASS |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.23 ; OOS: 3.02 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 43.10% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 43.10% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.32 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -21.0% ; DD: 21.2% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0404 ; SR Lift: -0.09 ; Sortino Lift: -0.11 ; CAGR Lift: -4.0% ; DD Red: -12.3% | FAIL |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 988.43 | 61.57 | 1.44 | 0.939 | 1.5 | 32.93 | 28.5 | 90 | 52.2 | 3.99 | 1.8 |
| ML (SMH Bull Core + Swing) | 840.16 | 56.88 | 1.34 | 0.907 | 1.38 | 45.81 | 28.1 | 96 | 44.8 | 2.92 | 1.66 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 356.15 | 35.66 | 0.97 | 0.69 | 0.97 | 38.63 | 30.2 | 89 | 52.8 | 2.75 | 1.16 |
| `Baseline (Adaptive `L_t`)` | 790.71 | 55.19 | 1.4 | 0.93 | 1.49 | 30.76 | 28.5 | 89 | 51.7 | 4.02 | 1.77 |
| ML (LightGBM + Platt) | 711.25 | 52.3 | 1.32 | 0.9 | 1.39 | 43.1 | 28.1 | 96 | 44.8 | 3.02 | 1.66 |
| Pure Pre-2022 Semi (Cash Swing) | 289.58 | 31.43 | 0.93 | 0.66 | 0.95 | 35.6 | 30.2 | 90 | 52.2 | 2.76 | 1.14 |
| Baseline (Fixed 20d) | 681.87 | 51.18 | 1.34 | 0.906 | 1.4 | 34.06 | 28.1 | 96 | 47.9 | 4.09 | 1.66 |
| SMH Buy & Hold | 178.81 | 22.88 | 0.62 | 0.389 | 0.61 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 127.21 | 17.93 | 0.51 | 0.298 | 0.5 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 88.23 | 13.55 | 0.46 | 0.259 | 0.44 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 68.86 | 11.1 | 0.39 | 0.216 | 0.38 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 82.63 | 12.87 | 0.43 | 0.242 | 0.42 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 32.04 | 5.74 | 0.2 | 0.112 | 0.2 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 61.04 | 10.05 | 0.41 | 0.223 | 0.4 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.92 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -20.69 | -20.76 | -2.7 | 0.0 | -2.13 | 20.95 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -20.95 | -21.02 | -2.51 | 0.0 | -1.98 | 21.16 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -21.07 | -21.14 | -2.63 | 0.0 | -2.07 | 21.33 | 89.6 | 14 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -20.5 | -20.57 | -2.72 | 0.0 | -2.14 | 20.76 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -21.02 | -21.1 | -2.52 | 0.0 | -1.99 | 21.23 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (Cash Swing) | -20.88 | -20.95 | -2.64 | 0.0 | -2.06 | 21.14 | 89.6 | 14 | 0.0 | 0.0 | -0.68 |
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
| Baseline (SMH Bull Core + Swing) | 1272.13 | 93.09 | 1.79 | 0.971 | 1.81 | 32.93 | 13.2 | 75 | 62.7 | 4.3 | 2.28 |
| ML (SMH Bull Core + Swing) | 1089.1 | 86.27 | 1.67 | 0.952 | 1.69 | 45.81 | 12.8 | 79 | 54.4 | 3.09 | 2.16 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 477.82 | 55.38 | 1.27 | 0.803 | 1.24 | 38.63 | 15.4 | 75 | 62.7 | 3.14 | 1.5 |
| `Baseline (Adaptive `L_t`)` | 1020.17 | 83.5 | 1.76 | 0.968 | 1.83 | 30.76 | 13.2 | 74 | 62.2 | 4.4 | 2.25 |
| ML (LightGBM + Platt) | 927.0 | 79.54 | 1.67 | 0.951 | 1.72 | 43.1 | 12.8 | 79 | 54.4 | 3.23 | 2.16 |
| Pure Pre-2022 Semi (Cash Swing) | 392.3 | 49.25 | 1.25 | 0.79 | 1.26 | 35.6 | 15.4 | 76 | 61.8 | 3.21 | 1.47 |
| Baseline (Fixed 20d) | 827.53 | 75.0 | 1.64 | 0.945 | 1.68 | 34.06 | 12.9 | 83 | 55.4 | 4.44 | 2.01 |
| SMH Buy & Hold | 332.04 | 44.44 | 1.04 | 0.656 | 1.02 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 260.49 | 38.01 | 0.88 | 0.538 | 0.87 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 172.59 | 28.65 | 0.95 | 0.592 | 0.9 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 154.58 | 26.46 | 1.0 | 0.632 | 0.98 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 188.03 | 30.45 | 1.0 | 0.632 | 0.97 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 102.43 | 19.38 | 0.63 | 0.344 | 0.62 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 98.78 | 18.84 | 0.9 | 0.555 | 0.89 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.47 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -20.50% | -20.57% | 9.1% | -2.72 | -2.14 | -20.76% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +39.21% | +39.58% | 20.3% | 1.50 | 1.53 | -20.05% | 6.0% | 24 | 70.8% | 3.47 | +1.04R |
| 2024 | +83.46% | +83.46% | 32.5% | 1.88 | 2.07 | -23.18% | 7.5% | 21 | 61.9% | 4.79 | +1.28R |
| 2025 | +120.01% | +121.40% | 33.3% | 2.44 | 2.66 | -16.39% | 20.4% | 12 | 66.7% | 45.91 | +8.58R |
| 2026 | +92.14% | +92.64% | 49.9% | 1.49 | 1.46 | -30.76% | 18.7% | 17 | 47.1% | 1.44 | +0.70R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -21.02% | -21.10% | 10.1% | -2.52 | -1.99 | -21.23% | 89.6% | 17 | 0.0% | 0.00 | -0.62R |
| 2023 | +46.22% | +46.66% | 20.8% | 1.71 | 1.79 | -19.46% | 6.0% | 25 | 68.0% | 4.22 | +0.89R |
| 2024 | +82.18% | +82.18% | 31.5% | 1.91 | 2.12 | -24.06% | 7.5% | 23 | 56.5% | 4.80 | +1.11R |
| 2025 | +102.64% | +103.79% | 31.0% | 2.33 | 2.58 | -19.77% | 20.4% | 12 | 66.7% | 30.52 | +8.58R |
| 2026 | +84.15% | +84.60% | 54.3% | 1.34 | 1.31 | -43.10% | 17.1% | 19 | 26.3% | 1.33 | +1.04R |
