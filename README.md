# Has the Structure of Risk Changed since COVID-19?

**In one sentence:** after 2022, US government bonds stopped hedging equities. The stock-bond correlation went from clearly negative to about zero, so a classic 60/40 portfolio is much less diversified than it used to be.

Group project by Matteo Piras, Marco D'Amico and Roberto Berardi. Empirical Methods in Finance, MSc Finance, HEC Lausanne, May 2026.

## What is in this repository

| File | What it is |
|---|---|
| [`Has_the_Structure_of_Risk_Changed_since_COVID-19.pdf`](Has_the_Structure_of_Risk_Changed_since_COVID-19.pdf) | **The report** (22 pages): question, literature, method, results, limits. Start here. |
| [`Has_the_Structure_of_Risk_Changed_since_COVID-19.ipynb`](Has_the_Structure_of_Risk_Changed_since_COVID-19.ipynb) | **The code** (Python, Jupyter notebook). All the models, tables and charts, with outputs already shown. |
| [`Multi_Asset_Daily_Data.xlsx`](Multi_Asset_Daily_Data.xlsx) | **The data**: daily prices and yields, 1990 to 2026. |
| [`figures/`](figures) | The main charts, shown below. |

## The question

Since COVID-19, has the structure of risk in financial markets changed? We split "risk" into three parts:
1. **Persistence:** do volatility shocks last longer than before?
2. **Co-movement:** do assets move together differently, especially stocks and bonds?
3. **Tails:** have extreme losses become more likely?

**Data:** daily, January 2005 to April 2026, nine assets: S&P 500, Euro Stoxx 50, MSCI Emerging Markets, US investment grade and high yield bonds, gold, oil, US and German 10-year government bonds. Before COVID = 2005 to 2019, after = 2021 to April 2026 (2020 left out as a transition year).

**Methods:** Student-t GARCH for each asset, DCC dynamic correlations, structural break tests with Newey-West (HAC) standard errors, a two-state Markov-switching model, and two portfolios (60/40 and Equal Risk Contribution).

## Main results

### 1. Bonds no longer hedge stocks

![Stock-bond correlation regimes](figures/stock_bond_correlation_regimes.png)

The correlation between the S&P 500 and the US 10-year bond (red = bonds not hedging, blue = bonds hedging). It turns persistently less negative after the 2022 rate hikes.

| Pair (with the S&P 500) | Before COVID | After COVID | Change |
|---|---|---|---|
| US 10-year government bond | -0.325 | -0.040 | +0.285 |
| US investment grade bonds | -0.222 | +0.083 | +0.305 |
| US high yield bonds | +0.380 | +0.514 | +0.134 |
| Gold | +0.042 | +0.115 | +0.073 |
| Oil | +0.253 | +0.142 | -0.111 |
| Euro Stoxx 50 | +0.586 | +0.514 | -0.072 |

All changes are significant (Welch t-test, p < 0.0001).

### 2. The real break was 2022, not COVID

| Break date tested | Shift in stock-bond correlation | HAC t-stat |
|---|---|---|
| March 2020 (COVID) | +0.244 | 8.6 |
| January 2022 (inflation and rate hikes) | +0.297 | 10.5 |

COVID caused a short spike that faded. The lasting change came when inflation stayed high and the Fed raised rates: then stocks and bonds started falling together.

### 3. Volatility did not permanently increase

Volatility persistence (GARCH alpha + beta) stayed close to 1 and was slightly **lower** after COVID for every asset. Tails stay fat (Student-t degrees of freedom below 10). So the change is in how assets move **together**, not in how volatile each one is.

### 4. What it means for portfolios

![ERC portfolio weights](figures/erc_portfolio_weights.png)

- **60/40 portfolio:** similar headline numbers (Sharpe 0.14 before, 0.15 after), but the protection from bonds has mostly gone.
- **Equal Risk Contribution portfolio:** Sharpe ratio fell from **0.29 to -0.25**. It gives bonds a large weight because they look low-risk, but that assumes they still hedge stocks.

![Dynamic correlations](figures/dynamic_correlations_with_sp500.png)

## Limits

The post-COVID sample is short (about 5 years), so we cannot say the new regime is permanent. Bond returns are approximated from yield changes (duration 8.5 and 9 years), which likely understates 2022 losses. DCC parameters are fixed at standard values (0.05, 0.93); a check with (0.02, 0.97) gives the same conclusions.

## How to run

Install Python with `pandas`, `numpy`, `statsmodels`, `scipy`, `matplotlib` and `openpyxl`. Keep the notebook and the Excel file in the same folder and run all cells.
