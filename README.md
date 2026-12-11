# Italian Aviation Market Concentration and Airport Network Polarization (2010–2019)

[![R](https://img.shields.io/badge/Language-R-blue.svg)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Research](https://img.shields.io/badge/Project-Empirical%20Research-green.svg)]()

## 1. Project Overview

This repository contains the R code, data-processing workflows, econometric models, and research outputs developed for an empirical study of market concentration and airport network polarization in the Italian aviation sector over the period 2010–2019.

The research investigates the evolution of competition and the spatial distribution of air traffic across Italian airports, focusing on the relationship between market concentration, airport size, network structure, and traffic distribution.

A central motivation is to investigate whether declining concentration at the market or route level can coexist with an increasing concentration of passenger traffic around a limited number of major airport hubs.

The project combines descriptive statistics, concentration indices, inequality measures, and econometric estimation to examine these dynamics.

## 2. Research Questions

The empirical analysis addresses the following questions:

- How did market concentration in the Italian aviation sector evolve between 2010 and 2019?
- Did the expansion of low-cost carriers contribute to changes in airport and route concentration?
- How is airport size associated with market concentration and passenger traffic distribution?
- Did passenger traffic become increasingly polarized around major airport hubs?
- What is the relationship between airport congestion, traffic volumes, and network concentration?

## 3. Data Sources

The analysis combines information from multiple sources:

| Source | Data | Frequency |
|---|---|---|
| ENAC | Airport passenger traffic and aircraft movements | Annual |
| Assaeroporti | Airport traffic statistics | Annual |
| Eurostat | Air transport network and route statistics | Monthly |

**Study period:** 2010–2019.

The datasets are processed and harmonized through dedicated R scripts before being used in the descriptive and econometric analyses.

Data availability and redistribution conditions depend on the original providers. Please consult their documentation and licensing terms before reusing the underlying datasets.

## 4. Econometric Methodology

The empirical strategy combines concentration measurement, inequality analysis, and regression-based estimation.

### 4.1 Market Concentration

The Herfindahl–Hirschman Index (HHI) is used to measure market concentration.

The index is calculated as:

\[
HHI_t = \sum_{i=1}^{N} s_{it}^{2}
\]

where \(s_{it}\) represents the market share of airport or operator \(i\) at time \(t\), depending on the unit of analysis.

### 4.2 Inequality and Traffic Polarization

The analysis uses:

- **Gini coefficient:** measures inequality in the distribution of airport traffic.
- **Lorenz curve:** provides a graphical representation of traffic distribution across airports.

These measures complement the HHI by distinguishing market concentration from the unequal spatial distribution of passenger traffic.

### 4.3 Econometric Models

The repository implements OLS and panel-data specifications, including Fixed Effects models.

The empirical specifications investigate relationships between concentration and explanatory variables such as:

- Passenger traffic.
- Airport size and market shares.
- Airport congestion.
- Network characteristics.
- Time-related effects.

Where appropriate, bounded dependent variables such as HHI and market shares are transformed using the logit function:

\[
\operatorname{logit}(HHI) =
\ln\left(\frac{HHI}{1-HHI}\right)
\]

### 4.4 Robust Statistical Inference

The analysis also implements heteroskedasticity and autocorrelation consistent (HAC) covariance estimators.

Newey–West standard errors are used in selected time-series specifications, with lag structures depending on the frequency of the data.

These corrections address potential heteroskedasticity and serial correlation in the regression residuals. Their suitability depends on the structure and number of observations in each specification.

## 5. Repository Structure

```text
airline-market-concentration/
│
├── data/
│   ├── raw/
│   └── processed/
│
├── document/
│
├── output/
│   ├── tables/
│   └── plots/
│
├── scripts/
│   ├── install_dependencies.R
│   ├── 01_data_cleaning.R
│   ├── 02_variables_enac.R
│   ├── 03_econometrics_enac.R
│   ├── 04_national_analysis.R
│   ├── 05_eurostat_clean_prep.R
│   ├── 06_eurostat_econometrics.R
│   └── 07_plots_generator.R
│
├── main.R
├── LICENSE
└── README.md
```

## 6. Installation and Requirements

### Prerequisites

- R (recommended: a recent version).
- RStudio Desktop (recommended).
- Internet connection for installing R packages.
- Access to the required input datasets.

### Required R packages

The project uses the following main packages:

| Package | Purpose |
|---|---|
| `tidyverse` | Data manipulation and visualization |
| `lubridate` | Date and time management |
| `readxl` | Importing Excel datasets |
| `plm` | Panel-data econometrics |
| `ineq` | Gini coefficient and Lorenz curve |
| `sandwich` | Robust covariance estimators |
| `lmtest` | Econometric hypothesis testing |
| `stargazer` | Regression tables |

### Installation

Clone the repository:

```bash
git clone https://github.com/vince0wl/airline-market-concentration.git
```

Open the repository folder in RStudio.

Install and load the required packages:

```r
source("scripts/install_dependencies.R")
```

## 7. How to Run the Analysis

The project is designed around a main execution script.

From the repository root directory, run:

```r
source("main.R")
```

The main script executes the analytical workflow sequentially:

| Step | Script | Description |
|---|---|---|
| 1 | `install_dependencies.R` | Package installation and loading |
| 2 | `01_data_cleaning.R` | Cleaning ENAC and Assaeroporti data |
| 3 | `02_variables_enac.R` | Construction of airport-level variables |
| 4 | `03_econometrics_enac.R` | OLS and Fixed Effects models |
| 5 | `04_national_analysis.R` | National concentration and inequality analysis |
| 6 | `05_eurostat_clean_prep.R` | Eurostat data preparation |
| 7 | `06_eurostat_econometrics.R` | Monthly network econometric analysis |
| 8 | `07_plots_generator.R` | Generation and export of figures |

**Important:** Before running the complete workflow, ensure that all required raw datasets are available in the expected directories. Check the individual scripts for the exact input filenames and paths.

## 8. Outputs

The analysis generates statistical tables and graphical outputs.

### Tables

The `output/tables/` directory is intended to contain:

- Descriptive statistics.
- Econometric regression tables.
- Model summaries.
- Robust standard-error estimates.
- Concentration and inequality statistics.

### Figures

The `output/plots/` directory contains the graphical outputs generated by the analysis, including:

- Lorenz curves.
- HHI and Gini comparisons.
- Airport size and concentration relationships.
- Airport network concentration patterns.
- Traffic seasonality.

These outputs are intended to support the empirical discussion and interpretation of the results.

## 9. Research Scope and Limitations

The empirical analysis focuses on the 2010–2019 period, ending before the COVID-19 pandemic and the structural disruption it caused to air transport.

The results should be interpreted in light of:

- The availability and consistency of historical airport-level data.
- Differences in frequency and aggregation across data sources.
- The limitations of concentration indices as measures of competition.
- Potential endogeneity and omitted-variable concerns in regression specifications.
- The limited time dimension of annual observations.

The econometric estimates identify empirical relationships and should not automatically be interpreted as causal effects.

## 10. References

The theoretical framework draws on the literature on industrial organization, market concentration, and competition, including:

- Sutton, J. (1991). *Sunk Costs and Market Structure: Price Competition, Advertising, and the Evolution of Concentration*. MIT Press.
- Demsetz, H. (1973). Industry structure, market rivalry, and public policy. *Journal of Law and Economics*, 16(1), 1–9.
- Oliveira (2016). [Complete bibliographic reference to be added.]

Additional references and data-provider documentation should be listed as the research bibliography is finalized.

## 11. License

This repository is distributed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Author:** vince0wl  
**Research topic:** Industrial Organization, Aviation Economics, Market Concentration, and Airport Networks  
**Period covered:** 2010–2019  
**Language:** R
