<img width="2054" height="1342" alt="image" src="https://github.com/user-attachments/assets/e329435a-d2fd-4940-a9da-4d15c8763428" /># Asia USD Credit — Portfolio Analytics & Risk Dashboard

An interactive fixed income analytics dashboard built in Python (Plotly Dash) for a 26-bond Asian USD-denominated credit portfolio, running on live market data from FRED (US Treasury yields and ICE BofA credit spread / total-return indices).

It brings together the tools a fixed income portfolio manager uses day to day: yield and spread analytics, rates and credit risk, scenario stress tests, VaR and return attribution.

<img width="2828" height="1442" alt="image" src="https://github.com/user-attachments/assets/5846b490-fc8b-4e65-b955-44da91f28efe" />
<img width="2048" height="872" alt="image" src="https://github.com/user-attachments/assets/c1e3fcfd-4517-4a7a-b9f2-e7efcdcd3105" />

---

## Highlights

| Area | What the dashboard does |
|---|---|
| **Market Monitor** | Live UST curve vs history, Asia / EM / US credit spreads (OAS), rich–cheap percentiles and z-scores, auto-generated market commentary |
| **Curve Analytics** | Bootstrapped zero & forward curves, Nelson–Siegel level / slope / curvature factors, PCA of daily yield changes |
| **Portfolio** | YTM, YTC, yield to worst, Z-spread / OAS, G-spread, modified & effective duration, convexity, spread duration, DTS; exposures by country, sector and rating; SGD-hedged yield; cash-flow ladder |
| **Rates Risk** | Key-rate durations; callable bonds priced on a calibrated Ho–Lee short-rate tree, showing negative convexity and how OAS depends on volatility |
| **Credit & Relative Value** | Fair-value spread model (cheap / rich screen), breakeven spreads, expected loss, Monte Carlo credit VaR from rating migrations |
| **Scenarios & VaR** | Full-revaluation stress tests (steepeners, flatteners, Covid-, 2022- and China-property-style shocks), custom shock sliders, historical VaR & expected shortfall |
| **Performance & Attribution** | Backtest vs the ICE BofA Asia index (tracking error, information ratio), Sharpe / Sortino / drawdown, monthly carry / curve / spread / convexity return attribution |

---

## Snippets!

### Portfolio analytics
<img width="2020" height="1356" alt="image" src="https://github.com/user-attachments/assets/c6bad347-be67-43aa-bb66-839ad2079452" />
<img width="2024" height="1194" alt="image" src="https://github.com/user-attachments/assets/7638370c-94ce-402c-b38a-7dc4c4cf5b17" />

### Rates risk — callable bond on a Ho–Lee tree
<img width="2048" height="1240" alt="image" src="https://github.com/user-attachments/assets/4a381bea-d160-4a56-b3fa-5044b5a8b8f8" />
<img width="2058" height="1354" alt="image" src="https://github.com/user-attachments/assets/a850fa10-921e-4a6c-94ca-b6ae1f57bc32" />

### Credit relative value & credit VaR
<img width="2060" height="1338" alt="image" src="https://github.com/user-attachments/assets/5af97d16-6c70-4ed1-9073-a88de83a3e89" />
<img width="2054" height="1342" alt="image" src="https://github.com/user-attachments/assets/2bce0e9b-9c57-4ac7-b681-3e2736fac1f9" />


### Scenario analysis & VaR
<img width="2036" height="1350" alt="image" src="https://github.com/user-attachments/assets/68513621-0a0a-45d8-a8ec-9284b916f4f0" />
<img width="2084" height="1326" alt="image" src="https://github.com/user-attachments/assets/343a2ce1-b64c-4e73-aa34-ac257bc76555" />


### Performance & return attribution
<img width="2048" height="1350" alt="image" src="https://github.com/user-attachments/assets/07cf189e-b645-4938-94a9-743e98153581" />
<img width="2038" height="984" alt="image" src="https://github.com/user-attachments/assets/dcdb0cc4-85a6-4492-ab51-e6eb9a0dc6a2" />


---

## Methods

- **Curve:** PCHIP interpolation of UST par yields, semi-annual bootstrap to zero / discount curves; Nelson–Siegel (Diebold–Li) factors; PCA
- **Bond analytics:** street-convention yields, YTW across all call dates, Z-spread, G-spread; effective duration / convexity and key-rate durations via curve bumps and full repricing
- **Callable bonds:** Ho–Lee binomial tree calibrated to the Treasury curve; OAS solved numerically; option value = straight bond − callable bond
- **Risk:** full-revaluation scenarios; historical-simulation VaR / ES using duration-times-spread (DTS) scaling; one-factor Gaussian copula credit VaR (CreditMetrics-style)
- **Attribution:** daily return split into carry, rates (level & curve), spread and convexity

## Data & notes

- Market data: FRED — US Treasury constant-maturity yields; ICE BofA option-adjusted spread and total-return indices (Asia EM Corporate, EM Corporate IG / HY, US Corporate IG / HY); USD/SGD.
- The portfolio is a model portfolio: issuer names are typical Asian USD credit issuers, but bond terms and spreads are illustrative (spreads are calibrated to live index levels). Not investment advice.

**Tech:** Python · Plotly Dash · pandas · NumPy · SciPy

*Source code available on request. I am Happy to showcase a live demo of the dashboard. *

~ Collin
