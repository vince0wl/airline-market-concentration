# Italian Aviation Market Concentration and Airport Network Polarization (2010–2019)

[![R](https://img.shields.io/badge/Language-R-blue.svg)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Research](https://img.shields.io/badge/Project-Empirical%20Research-green.svg)]()

## 1. Project Overview

This repository contains the R code, data-processing workflows, econometric models, and research outputs developed for an empirical study of market concentration and airport network polarization in the Italian aviation sector over the period 2010–2019.

The research investigates the evolution of competition and the spatial distribution of air traffic across Italian airports, focusing on the relationship between market concentration, airport size, network structure, and traffic distribution.

A central motivation is to investigate whether declining concentration at the market or route level can coexist with an increasing concentration of passenger traffic around a limited number of major airport hubs.

The project combines descriptive statistics, concentration indices, inequality measures, and econometric estimation to examine these dynamics.

## 2. Research Hypotheses

The empirical analysis addresses the following hypotheses:

- **H1:** The expansion of market size is expected to foster competition, leading to a reduction in average market concentration, as measured by the Herfindahl–Hirschman Index (HHI).
- **H2:** Market concentration (HHI) is expected to increase with the intensity of airport operations, measured by aircraft movements, and with the persistence of airport congestion.
- **H3:** Structural forces within the Italian aviation market are expected to drive an increasing concentration of passenger traffic around a limited number of dominant airport hubs.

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

The empirical strategy draws on established approaches in the academic literature and previous empirical studies on aviation economics and market concentration, building in particular on the contributions of Oliveira (2016), Demsetz (1973), Danesi and Lupi (2007), and Cohen and Mazzeo (2004). It combines concentration measurement, inequality analysis, and regression-based estimation, adapting established methodological frameworks to the specific characteristics of the Italian airport system.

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

## 9. Main Findings and Conclusions

Building on Danesi and Lupi (2007) and applying the empirical framework developed by Oliveira (2016), this study investigates the determinants of competition and market concentration in the Italian airport system over the period 2010–2019.

The findings highlight a dual pattern of market evolution:

- **Market expansion and deconcentration.** The growth in passenger demand and the expansion of the route network are associated with lower national market concentration. The entry and expansion of Low-Cost Carriers (LCCs), together with the development of new point-to-point connections, have intensified competition and challenged the historical position of incumbent carriers.

- **Persistence of major airport hubs.** Despite the overall decline in national concentration, major airports have maintained their competitive advantage. Operational intensity and capacity constraints appear to reinforce the market position of established hubs, with flight frequency potentially acting as both a quality-related advantage and a barrier to entry.

- **Increasing structural inequality.** A decline in the national HHI does not necessarily imply a more balanced distribution of passenger traffic across airports. The results point to a growing polarization of traffic around a limited number of major hubs and emerging LCC bases. Thus, increased competition across individual routes can coexist with persistent or increasing inequalities in the spatial distribution of airport traffic.

Overall, the Italian airport network has undergone a structural transformation: LCC expansion has weakened the dominance of traditional operators and increased route-level competition, while new centres of traffic concentration have emerged. The system has therefore become more competitive in terms of network development, but not necessarily more evenly distributed in terms of passenger traffic.

### Limitations and Future Research

The analysis is limited to the 2010–2019 period and therefore does not capture the structural changes brought about by the COVID-19 pandemic. Furthermore, the limited number of annual observations in the ENAC dataset constrains the explanatory power of the econometric models, making some findings primarily exploratory.

Future research could extend the analysis using more granular data, investigate the relationship between passenger and cargo traffic, and examine the competitive effects of high-speed rail and emerging technologies on airport capacity management and slot allocation.

The econometric estimates identify empirical relationships and should not automatically be interpreted as causal effects.

## 10. References

The empirical framework builds on previous contributions to the literature on airline competition, market concentration, and airport networks. In particular:

- Oliveira (2016), *What Drives Effective Competition in the Airline Industry?*, for the econometric analysis of airline market concentration.
- Danesi and Lupi (2007), *Spatial Concentration Analysis of Italian Domestic Air Transport Network*, for the application of the Gini coefficient to the spatial analysis of air transport networks.
- Cohen and Mazzeo (2004), *Competition, Product Differentiation and Quality Provision*, for the empirical analysis of competition and market differentiation.
- Demsetz (1973), *Industry Structure, Market Rivalry, and Public Policy*, for the theoretical relationship between industry structure and market rivalry.

A complete list of references is provided in the accompanying research document.

## 11. License

This repository is distributed under the MIT License. See [LICENSE](LICENSE) for details.

---

**Author:** vince0wl  
**Research topic:** Industrial Organization, Aviation Economics, Market Concentration, and Airport Networks  
**Period covered:** 2010–2019  
**Language:** R
