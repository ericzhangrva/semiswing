# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2397` -> Calibrated `0.2397` (Brier Skill Score: `0.0411`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.76 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.965 | PASS |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.64 ; OOS: 3.44 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 38.48% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 38.48% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.43 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -19.4% ; DD: 19.6% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0411 ; SR Lift: +0.10 ; Sortino Lift: +0.14 ; CAGR Lift: +12.7% ; DD Red: -5.3% | PASS |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.74 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.962 | PASS |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.73 ; OOS: 3.49 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 36.07% | PASS |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 36.07% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.40 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -19.4% ; DD: 19.6% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0411 ; SR Lift: +0.17 ; Sortino Lift: +0.19 ; CAGR Lift: +17.4% ; DD Red: -5.1% | PASS |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 756.04 | 54.82 | 1.34 | 0.902 | 1.37 | 33.17 | 27.1 | 97 | 48.5 | 3.24 | 1.43 |
| ML (SMH Bull Core + Swing) | 1001.86 | 62.98 | 1.43 | 0.934 | 1.49 | 38.48 | 27.1 | 95 | 44.2 | 3.44 | 1.6 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 231.07 | 27.59 | 0.79 | 0.535 | 0.78 | 44.78 | 30.4 | 96 | 51.0 | 1.81 | 0.91 |
| `Baseline (Adaptive `L_t`)` | 554.68 | 46.59 | 1.25 | 0.865 | 1.3 | 30.95 | 27.1 | 96 | 47.9 | 3.25 | 1.4 |
| ML (LightGBM + Platt) | 846.72 | 58.02 | 1.4 | 0.925 | 1.48 | 36.07 | 27.1 | 94 | 44.7 | 3.49 | 1.62 |
| Pure Pre-2022 Semi (Cash Swing) | 143.71 | 19.88 | 0.63 | 0.399 | 0.65 | 43.43 | 30.4 | 100 | 49.0 | 1.8 | 0.82 |
| Baseline (Fixed 20d) | 586.2 | 48.0 | 1.23 | 0.856 | 1.29 | 34.9 | 27.1 | 102 | 44.1 | 3.4 | 1.52 |
| SMH Buy & Hold | 174.75 | 22.84 | 0.62 | 0.386 | 0.61 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 120.91 | 17.51 | 0.5 | 0.29 | 0.49 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 86.44 | 13.52 | 0.46 | 0.257 | 0.44 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 66.45 | 10.93 | 0.39 | 0.21 | 0.38 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 77.9 | 12.44 | 0.42 | 0.231 | 0.41 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 30.61 | 5.59 | 0.2 | 0.109 | 0.19 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 61.55 | 10.26 | 0.42 | 0.229 | 0.41 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.59 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -18.43 | -18.5 | -2.66 | 0.0 | -2.1 | 18.7 | 89.6 | 15 | 0.0 | 0.0 | -0.58 |
| ML (SMH Bull Core + Swing) | -19.4 | -19.47 | -2.55 | 0.0 | -2.01 | 19.62 | 89.6 | 17 | 0.0 | 0.0 | -0.59 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -17.78 | -17.84 | -2.6 | 0.0 | -2.06 | 18.05 | 89.6 | 12 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -18.37 | -18.44 | -2.66 | 0.0 | -2.1 | 18.64 | 89.6 | 15 | 0.0 | 0.0 | -0.58 |
| ML (LightGBM + Platt) | -19.43 | -19.5 | -2.56 | 0.0 | -2.02 | 19.65 | 89.6 | 17 | 0.0 | 0.0 | -0.59 |
| Pure Pre-2022 Semi (Cash Swing) | -17.75 | -17.81 | -2.6 | 0.0 | -2.06 | 18.02 | 89.6 | 12 | 0.0 | 0.0 | -0.68 |
| Baseline (Fixed 20d) | -15.23 | -15.28 | -2.4 | 0.0 | -1.92 | 15.51 | 88.8 | 13 | 0.0 | 0.0 | -0.56 |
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
| Baseline (SMH Bull Core + Swing) | 949.29 | 82.24 | 1.66 | 0.945 | 1.66 | 33.17 | 11.1 | 82 | 57.3 | 3.46 | 1.8 |
| ML (SMH Bull Core + Swing) | 1266.9 | 94.97 | 1.76 | 0.965 | 1.8 | 38.48 | 11.2 | 78 | 53.8 | 3.64 | 2.07 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 302.59 | 42.7 | 1.04 | 0.653 | 1.01 | 44.78 | 15.3 | 84 | 58.3 | 1.99 | 1.14 |
| `Baseline (Adaptive `L_t`)` | 701.86 | 70.15 | 1.57 | 0.925 | 1.6 | 30.95 | 11.1 | 81 | 56.8 | 3.54 | 1.77 |
| ML (LightGBM + Platt) | 1074.84 | 87.58 | 1.74 | 0.962 | 1.79 | 36.07 | 11.2 | 77 | 54.5 | 3.73 | 2.11 |
| Pure Pre-2022 Semi (Cash Swing) | 196.25 | 31.95 | 0.89 | 0.535 | 0.89 | 43.43 | 15.3 | 88 | 55.7 | 2.04 | 1.02 |
| Baseline (Fixed 20d) | 709.33 | 70.55 | 1.52 | 0.907 | 1.56 | 34.9 | 11.4 | 89 | 50.6 | 3.66 | 1.82 |
| SMH Buy & Hold | 325.74 | 44.75 | 1.05 | 0.658 | 1.02 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 250.49 | 37.74 | 0.88 | 0.532 | 0.86 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 169.98 | 28.86 | 0.96 | 0.595 | 0.91 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 150.94 | 26.48 | 1.01 | 0.63 | 0.98 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 180.57 | 30.13 | 1.0 | 0.619 | 0.96 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 100.24 | 19.4 | 0.63 | 0.341 | 0.62 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 99.42 | 19.27 | 0.93 | 0.573 | 0.92 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.15 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -18.37% | -18.44% | 8.3% | -2.66 | -2.10 | -18.64% | 89.6% | 15 | 0.0% | 0.00 | -0.58R |
| 2023 | +29.00% | +29.26% | 19.6% | 1.15 | 1.15 | -21.80% | 3.6% | 26 | 65.4% | 2.68 | +0.77R |
| 2024 | +76.69% | +76.69% | 32.4% | 1.77 | 1.92 | -25.92% | 7.5% | 21 | 57.1% | 4.17 | +1.22R |
| 2025 | +77.04% | +77.85% | 32.2% | 1.83 | 1.84 | -16.39% | 20.4% | 16 | 50.0% | 9.77 | +5.31R |
| 2026 | +92.08% | +101.37% | 49.8% | 1.59 | 1.57 | -30.95% | 13.2% | 18 | 50.0% | 1.48 | +0.71R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -19.43% | -19.50% | 9.2% | -2.56 | -2.02 | -19.65% | 89.6% | 17 | 0.0% | 0.00 | -0.59R |
| 2023 | +37.78% | +38.14% | 18.8% | 1.55 | 1.59 | -17.89% | 6.0% | 24 | 66.7% | 3.79 | +0.86R |
| 2024 | +101.06% | +101.06% | 32.3% | 2.18 | 2.34 | -23.14% | 7.5% | 22 | 50.0% | 4.79 | +1.32R |
| 2025 | +131.66% | +133.22% | 36.4% | 2.41 | 2.61 | -19.07% | 20.4% | 12 | 58.3% | 33.71 | +8.39R |
| 2026 | +76.36% | +83.74% | 55.5% | 1.31 | 1.31 | -36.07% | 11.1% | 19 | 42.1% | 1.13 | +0.62R |
