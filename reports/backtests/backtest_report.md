# SemiSwing Walk-Forward Backtest Report (2022–2026 Out-of-Sample)

- **Data Health Score:** `100.0/100`
- **Warmup Training Period:** `2018-01-01` to `2021-12-31`
- **Out-of-Sample Walk-Forward Period:** `2022-01-01` to Present
- **Platt Calibration OOF Brier Score:** Raw `0.2405` -> Calibrated `0.2405` (Brier Skill Score: `0.0382`)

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
| `Gate 1: Modern AI Era Sharpe >= 1.60 (2023-2026)` | 1.63 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.942 | FAIL |
| `Gate 3: Profit Factor >= 2.00 (Gross Payoff Asymmetry)` | AI: 3.11 ; OOS: 2.93 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 43.83% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 43.83% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.20 (2022-2026 Full Cycle)` | 1.30 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -40%, DD <= 40%, Cash >= 80%)` | Ret: -20.9% ; DD: 21.1% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0382 ; SR Lift: -0.04 ; Sortino Lift: +0.00 ; CAGR Lift: +2.5% ; DD Red: -9.7% | FAIL |

### 2.2 Cash Swing Mode (100% Cash / T-Bill Secondary Default)

| Institutional Gate | Realized Metric | Gate Status |
| --- | --- | --- |
| `Gate 1: Modern AI Era Sharpe >= 1.50 (2023-2026)` | 1.61 | PASS |
| `Gate 2: Deflated Sharpe Probability >= 0.95 (K=14 trials)` | 0.940 | FAIL |
| `Gate 3: Profit Factor >= 1.50 (Gross Payoff Asymmetry)` | AI: 3.21 ; OOS: 3.00 | PASS |
| `Gate 4a: Modern AI Era Max DD <= 38.0% (vs SMH 40.2%)` | 41.96% | FAIL |
| `Gate 4b: Full OOS Max DD <= 40.0% (vs SMH 45.1%)` | 41.96% | FAIL |
| `Gate 5: Full OOS Sharpe >= 1.00 (2022-2026 Full Cycle)` | 1.28 | PASS |
| `Gate 6: 2022 Bear Stress (Ret >= -25%, DD <= 25%, Cash >= 80%)` | Ret: -21.1% ; DD: 21.3% ; Cash: 89.6% | PASS |
| `Gate 7: ML Alpha Dominance & Calibration (BSS > 0.02 & SR Lift >= +0.05 or Sortino Lift >= +0.02 or CAGR Lift >= +3.0% or DD Red >= 1.5%)` | BSS: 0.0382 ; SR Lift: -0.02 ; Sortino Lift: +0.01 ; CAGR Lift: +6.3% ; DD Red: -10.1% | PASS |

## 3. Full Out-of-Sample Walk-Forward (`2022–2026`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | 784.09 | 55.01 | 1.34 | 0.904 | 1.37 | 34.16 | 28.0 | 96 | 51.0 | 3.13 | 1.51 |
| ML (SMH Bull Core + Swing) | 830.88 | 56.62 | 1.3 | 0.893 | 1.36 | 43.83 | 28.0 | 99 | 45.5 | 2.93 | 1.6 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 273.97 | 30.38 | 0.85 | 0.587 | 0.84 | 38.91 | 31.0 | 100 | 51.0 | 2.11 | 0.9 |
| `Baseline (Adaptive `L_t`)` | 613.62 | 48.47 | 1.29 | 0.885 | 1.34 | 31.87 | 28.0 | 95 | 50.5 | 3.18 | 1.48 |
| ML (LightGBM + Platt) | 716.3 | 52.54 | 1.28 | 0.884 | 1.36 | 41.96 | 28.0 | 98 | 44.9 | 3.0 | 1.61 |
| Pure Pre-2022 Semi (Cash Swing) | 204.29 | 25.08 | 0.76 | 0.514 | 0.77 | 36.43 | 31.0 | 102 | 50.0 | 2.14 | 0.88 |
| Baseline (Fixed 20d) | 652.72 | 50.07 | 1.28 | 0.881 | 1.34 | 34.9 | 28.0 | 103 | 43.7 | 3.57 | 1.5 |
| SMH Buy & Hold | 186.25 | 23.55 | 0.63 | 0.401 | 0.63 | 45.14 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 134.09 | 18.66 | 0.52 | 0.309 | 0.52 | 45.52 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 92.86 | 14.12 | 0.48 | 0.273 | 0.46 | 34.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 72.33 | 11.57 | 0.41 | 0.227 | 0.4 | 34.83 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 77.09 | 12.18 | 0.41 | 0.227 | 0.4 | 42.02 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 35.54 | 6.31 | 0.22 | 0.119 | 0.22 | 38.49 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 63.71 | 10.42 | 0.43 | 0.236 | 0.42 | 24.5 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 21.9 | 4.06 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 4. View A — 2022 Bear Market Stress Test (`2022`)

| Strategy / Benchmark | Total Return (%) | CAGR (%) | Sharpe | Deflated SR Prob | Sortino | Max DD (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Baseline (SMH Bull Core + Swing) | -20.68 | -20.76 | -2.64 | 0.0 | -2.08 | 20.94 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (SMH Bull Core + Swing) | -20.93 | -21.01 | -2.46 | 0.0 | -1.94 | 21.15 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | -20.34 | -20.42 | -2.57 | 0.0 | -2.02 | 20.6 | 89.6 | 13 | 0.0 | 0.0 | -0.68 |
| `Baseline (Adaptive `L_t`)` | -20.49 | -20.56 | -2.65 | 0.0 | -2.08 | 20.75 | 89.6 | 15 | 0.0 | 0.0 | -0.62 |
| ML (LightGBM + Platt) | -21.06 | -21.14 | -2.48 | 0.0 | -1.95 | 21.27 | 89.6 | 17 | 0.0 | 0.0 | -0.62 |
| Pure Pre-2022 Semi (Cash Swing) | -20.18 | -20.26 | -2.58 | 0.0 | -2.03 | 20.45 | 89.6 | 13 | 0.0 | 0.0 | -0.68 |
| Baseline (Fixed 20d) | -15.71 | -15.77 | -2.35 | 0.0 | -1.89 | 15.99 | 88.8 | 13 | 0.0 | 0.0 | -0.56 |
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
| Baseline (SMH Bull Core + Swing) | 1014.46 | 83.37 | 1.67 | 0.951 | 1.67 | 34.16 | 12.6 | 81 | 60.5 | 3.35 | 1.9 |
| ML (SMH Bull Core + Swing) | 1077.14 | 85.91 | 1.63 | 0.942 | 1.67 | 43.83 | 12.6 | 82 | 54.9 | 3.11 | 2.06 |
| Pure Pre-2022 Semi (SMH Bull Core + Swing) | 369.4 | 47.53 | 1.12 | 0.714 | 1.09 | 38.91 | 16.3 | 87 | 58.6 | 2.37 | 1.14 |
| `Baseline (Adaptive `L_t`)` | 797.39 | 73.65 | 1.63 | 0.943 | 1.67 | 31.87 | 12.6 | 80 | 60.0 | 3.46 | 1.87 |
| ML (LightGBM + Platt) | 933.93 | 79.95 | 1.61 | 0.94 | 1.68 | 41.96 | 12.6 | 81 | 54.3 | 3.21 | 2.08 |
| Pure Pre-2022 Semi (Cash Swing) | 281.17 | 40.01 | 1.04 | 0.66 | 1.05 | 36.43 | 16.3 | 89 | 57.3 | 2.46 | 1.1 |
| Baseline (Fixed 20d) | 792.89 | 73.43 | 1.57 | 0.927 | 1.61 | 34.9 | 12.8 | 90 | 50.0 | 3.84 | 1.8 |
| SMH Buy & Hold | 343.56 | 45.45 | 1.05 | 0.669 | 1.04 | 40.19 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| SOXX Buy & Hold | 271.4 | 39.1 | 0.9 | 0.553 | 0.88 | 43.44 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| VGT Buy & Hold | 179.28 | 29.47 | 0.98 | 0.612 | 0.93 | 27.23 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| QQQ Buy & Hold | 159.81 | 27.14 | 1.03 | 0.651 | 1.01 | 22.77 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| AIQ Buy & Hold | 179.29 | 29.47 | 0.97 | 0.606 | 0.93 | 27.26 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| IGV Buy & Hold | 107.79 | 20.19 | 0.66 | 0.363 | 0.65 | 36.61 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| S&P 500 (SPY) Buy & Hold | 102.09 | 19.36 | 0.93 | 0.578 | 0.92 | 18.76 | 0.0 | 0 | 0.0 | 0.0 | 0.0 |
| 3M T-Bill Cash (DTB3) | 19.45 | 4.57 | 0.0 | 0.0 | 0.0 | 0.0 | 100.0 | 0 | 0.0 | 0.0 | 0.0 |

## 6. Yearly Breakdown — Baseline (Adaptive `L_t`, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -20.49% | -20.56% | 9.3% | -2.65 | -2.08 | -20.75% | 89.6% | 15 | 0.0% | 0.00 | -0.62R |
| 2023 | +39.21% | +39.58% | 20.3% | 1.50 | 1.53 | -20.05% | 6.0% | 24 | 70.8% | 3.47 | +1.04R |
| 2024 | +86.75% | +86.75% | 33.0% | 1.91 | 2.09 | -23.09% | 7.5% | 22 | 63.6% | 5.03 | +1.24R |
| 2025 | +77.04% | +77.85% | 32.2% | 1.83 | 1.84 | -16.39% | 20.4% | 16 | 50.0% | 9.77 | +5.31R |
| 2026 | +88.46% | +89.41% | 48.3% | 1.49 | 1.50 | -31.87% | 16.4% | 18 | 50.0% | 1.34 | +0.68R |

## 7. Yearly Breakdown — ML (LightGBM + Platt, Cash + T-Bill Interest)

| Year | Total Return (%) | CAGR (%) | Ann. Vol (%) | Sharpe | Sortino | Max Drawdown (%) | 100% Cash Days (%) | Trades | Win Rate (%) | Profit Factor | Avg R |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2022 | -21.06% | -21.14% | 10.2% | -2.48 | -1.95 | -21.27% | 89.6% | 17 | 0.0% | 0.00 | -0.62R |
| 2023 | +45.19% | +45.63% | 20.6% | 1.69 | 1.78 | -19.77% | 6.0% | 25 | 68.0% | 4.06 | +0.89R |
| 2024 | +82.42% | +82.42% | 32.5% | 1.87 | 2.05 | -23.48% | 7.5% | 23 | 52.2% | 4.19 | +1.05R |
| 2025 | +128.67% | +130.18% | 36.3% | 2.38 | 2.60 | -19.06% | 20.4% | 12 | 58.3% | 33.31 | +8.39R |
| 2026 | +64.84% | +65.50% | 55.2% | 1.12 | 1.15 | -41.96% | 16.4% | 21 | 38.1% | 0.91 | +1.02R |
