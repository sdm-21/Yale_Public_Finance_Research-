# Yale_Public_Finance_Research-
Reproducible panel-econometric research on public debt, government interest burdens, and private-sector credit in Sub-Saharan Africa (2000–2023).  
# Public Debt, Government Interest Burdens, and Private-Sector Credit in Sub-Saharan Africa
### A Reproducible Panel-Econometric Research Project | 2000–2023

**Research Area:** Public Finance and Financial Regulation  
**Researcher:** Solomon Dejenie

---

## 1. Project Overview

This project investigates the relationship between public-sector debt, government interest-payment burdens, and domestic private-sector credit in Sub-Saharan Africa over the period 2000–2023.

The research examines whether fiscal conditions are associated with private-sector credit availability while accounting for country-specific characteristics and common macroeconomic shocks.

Using country-year panel data from the World Bank's World Development Indicators (WDI), the study applies two-way fixed-effects (TWFE) econometric models, country-clustered standard errors, and independent numerical verification of regression coefficients.

The project emphasizes transparent empirical methods, reproducible Python programming, and careful interpretation of econometric evidence.

## 2. Research Questions

1. Is higher central-government debt associated with lower domestic private-sector credit?
2. Are government interest-payment burdens associated with private-sector credit?
3. Do the estimated relationships remain robust across alternative model specifications?
4. How do missing observations and differences in country coverage affect empirical results?

## 3. Data and Variables

**Source:** World Bank – World Development Indicators (WDI)

**Period:** 2000–2023  
**Geographic coverage:** Sub-Saharan Africa  
**Unit of analysis:** Country-year observations

| Variable | Description |
|---|---|
| `private_credit_gdp` | Domestic credit to private sector (% of GDP) |
| `central_gov_debt_gdp` | Central-government debt measure |
| `interest_payments_expense` | Government interest-payment measure |
| `gdp_growth` | GDP growth |
| `inflation` | Inflation |
| `tax_revenue_gdp` | Tax revenue (% of GDP) |

Exact indicator definitions, units, and coverage are documented using the corresponding source metadata.

## 4. Econometric Methodology

The principal empirical framework is a two-way fixed-effects panel regression:

\[
Credit_{it} = \beta_1 Fiscal_{it} + \gamma'X_{it}
+ \alpha_i + \lambda_t + \varepsilon_{it}
\]

Where:

- \(Credit_{it}\): Domestic private-sector credit.
- \(Fiscal_{it}\): Public-debt or interest-payment measure.
- \(X_{it}\): Macroeconomic control variables.
- \(\alpha_i\): Country fixed effects.
- \(\lambda_t\): Year fixed effects.
- \(\varepsilon_{it}\): Error term.

### Estimation and validation

- Two-way fixed-effects estimation using `statsmodels`.
- Country-clustered standard errors where specified.
- Alternative model specifications and sample-sensitivity analysis.
- Independent coefficient verification using `numpy.linalg.lstsq`.
- Data-quality, missingness, and sample-composition diagnostics.

The independent least-squares procedure checks numerical coefficient reproduction. It does not independently establish causal validity or verify statistical inference.

## 5. Repository Structure

```text
Yale_Public_Finance_Research/
│
├── README.md
├── requirements.txt
├── main.py
│
├── config/
├── src/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── notebooks/
│   └── Yale_PreDoctoral_Python_Coding_Sample.ipynb
│
├── outputs/
│   ├── figures/
│   ├── tables/
│   ├── diagnostics/
│   └── logs/
│
└── docs/
    └── research_writing_sample.pdf
```

*This is the intended project structure. The final repository should list only files and folders that have actually been created.*

## 6. Technology Stack

- Python
- Pandas
- NumPy
- Statsmodels
- Matplotlib
- Jupyter Notebook / JupyterLab
- Git and GitHub
- World Bank WDI data

## 7. Reproducibility

Install the dependencies:

```bash
python -m pip install -r requirements.txt
```

For a notebook-based implementation:

```bash
jupyter lab
```

Open the research notebook in the `notebooks/` directory and execute the analysis sequentially.

The final repository should include the actual environment requirements and instructions for obtaining the source data.

## 8. Research Limitations

The analysis recognizes several empirical limitations:

1. Uneven availability of public-finance indicators across countries and years.
2. Differences in estimation samples across model specifications.
3. Potential limitations of conventional cluster-robust inference when the number of country clusters is small.
4. Potential endogeneity and reverse causality between government borrowing and private-sector credit.
5. Differences in fiscal-indicator definitions and reporting practices.

The findings should therefore be interpreted as conditional empirical associations rather than established causal effects.

## 9. Academic Contribution

This project demonstrates practical research capabilities in:

- Applied public-finance research.
- International macroeconomic panel-data analysis.
- Econometric modeling and statistical inference.
- Reproducible Python-based research.
- Data validation and missing-data diagnostics.
- Independent computational verification.
- Research documentation and empirical interpretation.

## 10. References

- World Bank. *World Development Indicators*.
- Cameron, A. C., & Miller, D. L. (2015). A practitioner's guide to cluster-robust inference. *Journal of Human Resources, 50*(2), 317–372. https://doi.org/10.3368/jhr.50.2.317
- Mbate, M. (2013). Domestic debt, private sector credit and economic growth in Sub-Saharan Africa. *African Development Review, 25*(4), 434–446. https://doi.org/10.1111/1467-8268.12040
- Colak, G., Habimana, O., & Korkeamäki, T. (2025). The effects of government debt on corporate borrowing in developing economies: Evidence from Africa. *Journal of International Business Studies, 56*, 874–900. https://doi.org/10.1057/s41267-025-00791-1

## 11. Researcher

**Solomon Dejenie**  
MScFE Candidate | Foundation of Financial Engineering (WQU)  
Computer Science and Data Instructor | Econometrics and Data Analysis

- GitHub: https://github.com/solomon-dejenie
- LinkedIn: https://www.linkedin.com/in/solomon-dejenie/

---

*This repository is an independent academic research and coding sample. It does not represent an official Yale University project, endorsement, or affiliation.*

