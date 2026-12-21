# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2403` -> Calibrated `0.2403` (Brier Skill Score: `0.0389`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.50 | FAIL |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.905 | FAIL |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 2.12 ; OOS: 2.01 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 46.14% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 46.14% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.19 | FAIL |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -18.6% ; DD: 19.1% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0389 ; SR Lift: -0.19 ; Sortino Lift: -0.16 ; CAGR Lift: -16.1% ; DD Red: -11.5% | FAIL |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.44 | FAIL |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.885 | FAIL |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 2.36 ; OOS: 2.21 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 44.54% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 44.54% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.12 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -18.7% ; DD: 19.2% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0389 ; SR Lift: -0.22 ; Sortino Lift: -0.21 ; CAGR Lift: -16.5% ; DD Red: -13.1% | FAIL |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 803.68 | 56.03 | 1.35 | 0.908 | 1.15 | 34.66 | 28.1 | 94 | 48.9 | 3.37 | 1.81 |
| ML (SMH Bull Core + Swing) | 536.93 | 45.38 | 1.19 | 0.833 | 1.01 | 46.14 | 27.7 | 102 | 40.2 | 2.01 | 1.46 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 245.17 | 28.45 | 0.81 | 0.551 | 0.69 | 39.2 | 30.5 | 93 | 51.6 | 2.08 | 0.97 |
| `Baseline (Adaptive `L_t`)` | 659.01 | 50.62 | 1.32 | 0.898 | 1.14 | 31.44 | 28.1 | 93 | 48.4 | 3.41 | 1.79 |
| ML (LightGBM + Platt) | 418.76 | 39.47 | 1.12 | 0.795 | 0.97 | 44.54 | 27.7 | 102 | 40.2 | 2.21 | 1.46 |
| Pure Pre-2022 Semi (Cash Swing) | 177.17 | 22.88 | 0.71 | 0.465 | 0.6 | 36.51 | 30.5 | 96 | 50.0 | 2.05 | 0.91 |
| Baseline (Fixed 20d) | 616.62 | 48.88 | 1.28 | 0.881 | 1.11 | 33.41 | 27.7 | 102 | 46.1 | 3.51 | 1.48 |
| SMH Buy & Hold | 199.33 | 24.8 | 0.67 | 0.432 | 0.67 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 145.72 | 19.92 | 0.56 | 0.338 | 0.55 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 94.58 | 14.4 | 0.5 | 0.292 | 0.48 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 73.16 | 11.73 | 0.44 | 0.244 | 0.43 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 88.25 | 13.64 | 0.48 | 0.272 | 0.47 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 33.18 | 5.96 | 0.22 | 0.122 | 0.22 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 63.44 | 10.44 | 0.45 | 0.255 | 0.45 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 18.89 | 3.56 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -19.47 | -19.54 | -2.68 | 0.0 | -0.83 | 19.69 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -18.58 | -18.64 | -2.57 | 0.0 | -0.8 | 19.05 | 89.6 | 17 | 0.0 | 0.0 | -0.6 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -18.75 | -18.82 | -2.52 | 0.0 | -0.76 | 19.49 | 89.6 | 12 | 0.0 | 0.0 | -0.7 |
| `Baseline (Adaptive `L_t`)` | -19.27 | -19.34 | -2.7 | 0.0 | -0.83 | 19.5 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -18.73 | -18.8 | -2.6 | 0.0 | -0.81 | 19.2 | 89.6 | 17 | 0.0 | 0.0 | -0.6 |
| Pure Pre-2022 Semi (Cash Swing) | -18.55 | -18.62 | -2.53 | 0.0 | -0.76 | 19.29 | 89.6 | 12 | 0.0 | 0.0 | -0.7 |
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
| Baseline (SMH Bull Core + Swing) | 1022.02 | 84.36 | 1.69 | 0.952 | 1.57 | 34.66 | 12.6 | 79 | 58.2 | 3.62 | 2.27 |
| ML (SMH Bull Core + Swing) | 682.14 | 68.27 | 1.5 | 0.905 | 1.41 | 46.14 | 12.0 | 85 | 48.2 | 2.12 | 1.88 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 324.77 | 44.19 | 1.07 | 0.676 | 1.0 | 39.2 | 15.6 | 81 | 59.3 | 2.33 | 1.22 |
| `Baseline (Adaptive `L_t`)` | 840.06 | 76.29 | 1.66 | 0.949 | 1.58 | 31.44 | 12.6 | 78 | 57.7 | 3.72 | 2.25 |
| ML (LightGBM + Platt) | 538.24 | 59.83 | 1.44 | 0.885 | 1.37 | 44.54 | 12.0 | 85 | 48.2 | 2.36 | 1.88 |
| Pure Pre-2022 Semi (Cash Swing) | 240.25 | 36.32 | 0.98 | 0.608 | 0.91 | 36.51 | 15.6 | 84 | 57.1 | 2.36 | 1.14 |
| Baseline (Fixed 20d) | 740.16 | 71.35 | 1.58 | 0.928 | 1.49 | 33.41 | 12.2 | 89 | 52.8 | 3.79 | 1.78 |
| SMH Buy & Hold | 363.84 | 47.43 | 1.11 | 0.709 | 1.1 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 289.85 | 41.09 | 0.96 | 0.596 | 0.94 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 181.78 | 29.97 | 1.03 | 0.649 | 0.98 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 161.07 | 27.48 | 1.09 | 0.69 | 1.06 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 196.89 | 31.7 | 1.08 | 0.684 | 1.05 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 104.18 | 19.8 | 0.68 | 0.379 | 0.67 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 101.75 | 19.43 | 1.0 | 0.626 | 0.98 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 14.82 | 3.56 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -19.27% | -19.34% | 9.1% | -2.70 | -0.83 | -19.50% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +38.78% | +39.14% | 20.3% | 1.56 | 1.57 | -20.15% | 6.0% | 24 | 70.8% | 3.47 | +1.04R |
| 2024 | +86.40% | +86.40% | 32.4% | 1.98 | 2.09 | -22.01% | 7.5% | 22 | 63.6% | 5.06 | +1.25R |
| 2025 | +93.17% | +94.19% | 33.6% | 2.05 | 1.79 | -17.31% | 20.4% | 16 | 43.8% | 10.48 | +7.21R |
| 2026 | +85.01% | +88.78% | 51.2% | 1.43 | 1.31 | -31.44% | 16.4% | 16 | 43.8% | 1.11 | +0.47R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -18.73% | -18.80% | 9.2% | -2.60 | -0.81 | -19.20% | 89.6% | 17 | 0.0% | 0.00 | -0.60R |
| 2023 | +43.05% | +43.47% | 20.4% | 1.70 | 1.78 | -19.31% | 6.0% | 25 | 68.0% | 4.12 | +0.88R |
| 2024 | +89.92% | +89.92% | 31.8% | 2.08 | 2.18 | -22.65% | 7.5% | 24 | 45.8% | 3.83 | +1.06R |
| 2025 | +71.70% | +72.44% | 32.0% | 1.76 | 1.57 | -21.60% | 20.4% | 15 | 46.7% | 8.93 | +7.74R |
| 2026 | +37.26% | +38.70% | 47.8% | 0.85 | 0.80 | -44.54% | 14.3% | 21 | 28.6% | 0.43 | -0.19R |
