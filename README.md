# Asia USD Credit — Portfolio Analytics & Risk Dashboard

An interactive fixed income analytics dashboard built in **Python (Plotly Dash)** for a 26-bond Asian USD-denominated credit portfolio, running on **live market data** from FRED (US Treasury yields and ICE BofA credit spread / total-return indices).

It brings together the tools a fixed income portfolio manager uses day to day: yield and spread analytics, rates and credit risk, scenario stress tests, VaR and return attribution.

![Market Monitor](images/01_market_monitor.png)

---

## Highlights

| Area | What the dashboard does |
|---|---|
| **Market Monitor** | Live UST curve vs history, Asia / EM / US credit spreads (OAS), rich–cheap percentiles and z-scores, auto-generated market commentary |
| **Curve Analytics** | Bootstrapped zero & forward curves, Nelson–Siegel level / slope / curvature factors, PCA of daily yield changes |
| **Portfolio** | YTM, YTC, **yield to worst**, Z-spread / **OAS**, G-spread, modified & effective duration, convexity, spread duration, DTS; exposures by country, sector and rating; SGD-hedged yield; cash-flow ladder |
| **Rates Risk** | Key-rate durations; callable bonds priced on a calibrated **Ho–Lee short-rate tree**, showing negative convexity and how OAS depends on volatility |
| **Credit & Relative Value** | Fair-value spread model (cheap / rich screen), breakeven spreads, expected loss, **Monte Carlo credit VaR** from rating migrations |
| **Scenarios & VaR** | Full-revaluation stress tests (steepeners, flatteners, Covid-, 2022- and China-property-style shocks), custom shock sliders, historical VaR & expected shortfall |
| **Performance & Attribution** | Backtest vs the ICE BofA Asia index (tracking error, information ratio), Sharpe / Sortino / drawdown, monthly **carry / curve / spread / convexity** return attribution |

---

## Screenshots

### Portfolio analytics
![Portfolio](images/02_portfolio.png)

### Rates risk — callable bond on a Ho–Lee tree
![Rates Risk](images/03_rates_risk.png)

### Credit relative value & credit VaR
![Credit](images/04_credit.png)

### Scenario analysis & VaR
![Scenarios](images/05_scenarios.png)

### Performance & return attribution
![Attribution](images/06_attribution.png)

---

## Methods

- **Curve:** PCHIP interpolation of UST par yields, semi-annual bootstrap to zero / discount curves; Nelson–Siegel (Diebold–Li) factors; PCA
- **Bond analytics:** street-convention yields, YTW across all call dates, Z-spread, G-spread; effective duration / convexity and key-rate durations via curve bumps and full repricing
- **Callable bonds:** Ho–Lee binomial tree calibrated to the Treasury curve; OAS solved numerically; option value = straight bond − callable bond
- **Risk:** full-revaluation scenarios; historical-simulation VaR / ES using duration-times-spread (DTS) scaling; one-factor Gaussian copula credit VaR (CreditMetrics-style)
- **Attribution:** daily return split into carry, rates (level & curve), spread and convexity

## Data & notes

- Market data: FRED — US Treasury constant-maturity yields; ICE BofA option-adjusted spread and total-return indices (Asia EM Corporate, EM Corporate IG / HY, US Corporate IG / HY); USD/SGD.
- The portfolio is a **model portfolio**: issuer names are typical Asian USD credit issuers, but bond terms and spreads are illustrative (spreads are calibrated to live index levels). Not investment advice.

**Tech:** Python · Plotly Dash · pandas · NumPy · SciPy

*Source code available on request.*
