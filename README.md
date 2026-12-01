# Volatility, Stationarity, and Tail Risk in the NIFTY 50: An Empirical Time-Series Study

**Author:** Uttam Tiwari — M.S. Quantitative Economics, Indian Statistical Institute (ISI), Delhi  
**Data:** NIFTY 50 (`^NSEI`) Daily Closing Prices, Jan 2015 – Nov 2026 ($n = 2,930$ trading days; $2,929$ daily log returns)

---

## Overview
This project evaluates return predictability, conditional volatility clustering, and 1-day 99% Value at Risk (VaR) calibration on the NIFTY 50 equity index using classical time-series econometrics in Python. All models follow a strict chronological split (**Train:** 2015–2021, $n = 1,719$; **Test:** 2022–2026, $n = 1,210$) with walk-forward evaluation to prevent look-ahead bias.

---

## Key Empirical Results

### 1. Stationarity & Spurious Regression Diagnostics
* **Unit-Root Testing:** Raw NIFTY 50 price levels are integrated of order one, $I(1)$ (ADF $= -0.0513, p = 0.9541$; KPSS $= 8.8276, p \le 0.01$), whereas daily log returns $r_t = \ln(P_t / P_{t-1})$ are covariance-stationary $I(0)$ (ADF $= -14.9132, p < 0.0001$; KPSS $= 0.0483, p \ge 0.10$).
* **Spurious Regression Proof:** Regressing raw NIFTY 50 levels on USD/INR levels produces $R^2 = 0.8529$ and $t = 130.09$, illustrating the Granger–Newbold spurious regression artifact on non-stationary series.

### 2. Return Forecasting (`ARIMA(1,0,1)` vs. Naive Benchmark)
| Model | Out-of-Sample RMSE (%) | Out-of-Sample MAE (%) |
| :--- | :---: | :---: |
| **Naive Zero-Return Benchmark** ($E[r_t] = 0$) | `0.8744` | `0.6397` |
| **`ARIMA(1,0,1)` Walk-Forward** | `0.8734` | `0.6392` |

* `ARIMA(1,0,1)` reduces out-of-sample RMSE by only `0.11%` (`0.0010` percentage points) with statistically insignificant AR(1) ($\phi = -0.1927, p = 0.491$) and MA(1) ($\theta = 0.1635, p = 0.565$) parameters, confirming weak-form efficiency in daily index returns.

### 3. Conditional Volatility (`GARCH(1,1)`) & 1-Day 99% VaR Backtesting
| 99% VaR Methodology ($N = 1,210$ Test Days) | Expected Breaches (1%) | Observed Breaches | Breach Rate | Kupiec POF LR ($p$-value) |
| :--- | :---: | :---: | :---: | :---: |
| **Dynamic `GARCH(1,1)` 99% VaR** | `12.1` | `14` | `1.16%` | `0.287` ($p = 0.592$) |
| **Static Historical 99% VaR (`-2.97%`)** | `12.1` | `5` | `0.41%` | `5.400` ($p = 0.020$) |

* **Volatility Persistence:** `GARCH(1,1)` estimates $\omega = 0.0250$, $\alpha = 0.1028$, and $\beta = 0.8748$ ($\alpha + \beta = 0.9776$), implying a volatility shock half-life of $\approx 30.6$ trading days and an unconditional daily volatility of `1.06%`.
* **Dynamic vs. Static Risk Calibration:** Dynamic `GARCH(1,1)` VaR adapts to shifting volatility regimes and passes the Kupiec POF test ($p = 0.592$), whereas static historical simulation VaR (`-2.97%`) remains permanently anchored to the March 2020 crash (`-13.90%`) and is rejected for over-conservatism ($p = 0.020$).

---

## Methodological Limitations & Extensions
1. **Heavy-Tailed Innovations:** Daily returns exhibit excess kurtosis exceeding `21` (`21.29` full sample; `21.28` training residuals; Jarque–Bera $p < 10^{-15}$). Replacing Gaussian innovations with Student-$t$ or skewed-$t$ innovations would better capture extreme tail risk.
2. **Breach Clustering:** While the Kupiec POF test verifies unconditional breach frequency, supplementing it with Christoffersen's independence and conditional-coverage tests would formally evaluate breach clustering during volatile periods.

---

## Repository Structure
* [`NIFTY 50 Time-Series Forecasting & VaR One-Page Summary.pdf`](./NIFTY%2050%20Time-Series%20Forecasting%20%26%20VaR%20One-Page%20Summary.pdf) — Executive 1-page visual summary of methodology, results, and takeaways.
* [`NIFTY50_Empirical_Report.pdf`](./NIFTY50_Empirical_Report.pdf) — Full 4-page empirical research report with econometric derivations, tables, and diagnostic plots.
* [`nifty50_arima_garch_var.ipynb`](./nifty50_arima_garch_var.ipynb) — Reproducible Python notebook implementing data diagnostics, ADF/KPSS tests, walk-forward ARIMA, `GARCH(1,1)`, and Kupiec POF backtesting.

---

## Tech Stack
`Python` • `pandas` • `numpy` • `statsmodels` • `arch` • `scipy` • `scikit-learn` • `matplotlib` • `yfinance`
