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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.66 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.947 | FAIL |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.28 ; OOS: 3.09 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 39.58% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 39.58% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.33 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -21.1% ; DD: 21.4% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0389 ; SR Lift: +0.01 ; Sortino Lift: +0.04 ; CAGR Lift: +6.1% ; DD Red: -6.4% | PASS |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.66 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.948 | FAIL |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.35 ; OOS: 3.13 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 37.81% | PASS |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 37.81% | PASS |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.32 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -21.2% ; DD: 21.4% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0389 ; SR Lift: -0.05 ; Sortino Lift: -0.03 ; CAGR Lift: +4.5% ; DD Red: -6.9% | FAIL |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 722.69 | 53.62 | 1.31 | 0.89 | 1.34 | 33.17 | 27.5 | 94 | 50.0 | 3.32 | 1.51 |
| ML (SMH Bull Core + Swing) | 829.72 | 57.5 | 1.33 | 0.898 | 1.38 | 39.58 | 27.1 | 96 | 41.7 | 3.09 | 1.51 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 311.08 | 33.37 | 0.92 | 0.644 | 0.92 | 38.81 | 29.5 | 92 | 53.3 | 2.34 | 1.04 |
| `Baseline (Adaptive `L_t`)` | 663.08 | 51.29 | 1.35 | 0.907 | 1.41 | 30.95 | 27.2 | 92 | 52.2 | 3.51 | 1.49 |
| ML (LightGBM + Platt) | 734.15 | 54.05 | 1.32 | 0.896 | 1.39 | 37.81 | 27.1 | 96 | 41.7 | 3.13 | 1.51 |
| Pure Pre-2022 Semi (Cash Swing) | 249.34 | 29.02 | 0.87 | 0.602 | 0.89 | 36.36 | 29.5 | 96 | 51.0 | 2.37 | 0.97 |
| Baseline (Fixed 20d) | 687.42 | 52.26 | 1.31 | 0.893 | 1.38 | 34.9 | 27.2 | 98 | 45.9 | 3.66 | 1.64 |
| SMH Buy & Hold | 175.01 | 22.89 | 0.62 | 0.387 | 0.61 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 122.44 | 17.69 | 0.5 | 0.292 | 0.49 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 83.88 | 13.21 | 0.45 | 0.25 | 0.43 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 65.02 | 10.74 | 0.38 | 0.205 | 0.37 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 74.79 | 12.05 | 0.41 | 0.222 | 0.4 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 25.66 | 4.76 | 0.17 | 0.098 | 0.17 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 60.83 | 10.16 | 0.41 | 0.226 | 0.41 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.57 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -20.69 | -20.76 | -2.7 | 0.0 | -2.13 | 20.95 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -21.15 | -21.23 | -2.52 | 0.0 | -1.98 | 21.37 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -20.34 | -20.42 | -2.57 | 0.0 | -2.02 | 20.6 | 89.6 | 13 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -20.5 | -20.57 | -2.72 | 0.0 | -2.14 | 20.76 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -21.24 | -21.31 | -2.53 | 0.0 | -1.99 | 21.45 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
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
| Baseline (SMH Bull Core + Swing) | 937.12 | 81.81 | 1.65 | 0.942 | 1.66 | 33.17 | 11.7 | 79 | 59.5 | 3.59 | 1.92 |
| ML (SMH Bull Core + Swing) | 1078.95 | 87.87 | 1.66 | 0.947 | 1.7 | 39.58 | 11.2 | 79 | 50.6 | 3.28 | 1.97 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 415.98 | 52.1 | 1.21 | 0.764 | 1.19 | 38.81 | 14.2 | 79 | 62.0 | 2.63 | 1.33 |
| `Baseline (Adaptive `L_t`)` | 859.66 | 78.24 | 1.71 | 0.956 | 1.75 | 30.95 | 11.3 | 77 | 62.3 | 3.84 | 1.9 |
| ML (LightGBM + Platt) | 958.87 | 82.78 | 1.66 | 0.948 | 1.72 | 37.81 | 11.2 | 79 | 50.6 | 3.35 | 1.97 |
| Pure Pre-2022 Semi (Cash Swing) | 337.61 | 45.83 | 1.17 | 0.74 | 1.19 | 36.36 | 14.2 | 83 | 59.0 | 2.71 | 1.22 |
| Baseline (Fixed 20d) | 834.12 | 77.02 | 1.61 | 0.935 | 1.66 | 34.9 | 11.5 | 85 | 52.9 | 3.93 | 1.97 |
| SMH Buy & Hold | 326.15 | 44.84 | 1.05 | 0.658 | 1.02 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 252.92 | 38.03 | 0.89 | 0.536 | 0.86 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 166.29 | 28.44 | 0.95 | 0.584 | 0.9 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 148.79 | 26.23 | 1.0 | 0.622 | 0.97 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 175.67 | 29.58 | 0.98 | 0.606 | 0.94 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 92.66 | 18.25 | 0.6 | 0.315 | 0.59 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 98.53 | 19.16 | 0.93 | 0.567 | 0.91 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.13 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -20.50% | -20.57% | 9.1% | -2.72 | -2.14 | -20.76% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +36.56% | +36.90% | 20.4% | 1.40 | 1.43 | -20.05% | 6.0% | 24 | 70.8% | 4.88 | +1.24R |
| 2024 | +101.00% | +101.00% | 31.4% | 2.23 | 2.45 | -18.91% | 6.0% | 19 | 73.7% | 7.36 | +1.00R |
| 2025 | +77.04% | +77.85% | 32.2% | 1.83 | 1.84 | -16.39% | 20.4% | 16 | 50.0% | 9.77 | +5.31R |
| 2026 | +92.05% | +101.94% | 49.9% | 1.59 | 1.57 | -30.95% | 12.8% | 18 | 50.0% | 1.48 | +0.71R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -21.24% | -21.31% | 10.1% | -2.53 | -1.99 | -21.45% | 89.6% | 17 | 0.0% | 0.00 | -0.62R |
| 2023 | +42.80% | +43.21% | 20.8% | 1.59 | 1.68 | -19.34% | 6.0% | 25 | 68.0% | 5.55 | +1.07R |
| 2024 | +83.77% | +83.77% | 31.6% | 1.93 | 2.14 | -23.31% | 7.5% | 23 | 39.1% | 3.34 | +0.77R |
| 2025 | +128.21% | +129.72% | 36.5% | 2.36 | 2.59 | -20.28% | 20.4% | 12 | 58.3% | 30.38 | +8.39R |
| 2026 | +71.28% | +78.51% | 55.8% | 1.26 | 1.23 | -37.81% | 10.7% | 19 | 36.8% | 1.07 | +0.55R |
