# Has the Structure of Risk Changed since COVID-19?

Group project by Matteo Piras, Marco D'Amico and Roberto Berardi. Empirical Methods in Finance, MSc Finance, HEC Lausanne, May 2026.

The question: since COVID-19, has the structure of financial market risk changed? Risk is split into three parts: how long volatility shocks last, how assets move together, and how fat the tails are.

**Data:** daily, January 2005 to April 2026. S&P 500, Euro Stoxx 50, MSCI EM, US investment grade and high yield bonds, gold, oil, and US and German 10-year bonds.

**Methods:** Student-t GARCH, DCC dynamic correlations, structural break tests with Newey-West (HAC) standard errors, a two-state Markov-switching model, and a 60/40 and Equal Risk Contribution portfolio.

**Main findings**
- The stock-bond correlation (S&P 500 vs US 10-year bond) moved from -0.325 before COVID to -0.040 after: bonds no longer hedge equities.
- The bigger break is the 2022 inflation and rate-hiking cycle, not the pandemic itself.
- Volatility of single assets did not permanently increase, and tails stay fat.
- The 60/40 portfolio looks similar on the surface but has lost most of its diversification, and the ERC portfolio Sharpe ratio fell from 0.29 to -0.25.

**Files**
- `Has_the_Structure_of_Risk_Changed_since_COVID-19.pdf`: the full report.
- `Has_the_Structure_of_Risk_Changed_since_COVID-19.ipynb`: the code, with outputs.
- `Multi_Asset_Daily_Data.xlsx`: the dataset used by the notebook.

To run it, keep the notebook and the data file in the same folder.
