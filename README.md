<h1 align="center">Life Expectancy and the Limit of Human Lifespan</h1>

<p align="center"><b>Trends in life expectancy, and an extreme value analysis of supercentenarian deaths</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/R-276DC3?style=for-the-badge&logo=r&logoColor=white" alt="R">
  <img src="https://img.shields.io/badge/Shiny-1A6DB3?style=for-the-badge&logo=rstudioide&logoColor=white" alt="Shiny">
  <img src="https://img.shields.io/badge/Plotly-3F4F75?style=for-the-badge&logo=plotly&logoColor=white" alt="Plotly">
</p>

<p align="center">
  <a href="https://www.lifetable.de"><img src="https://img.shields.io/badge/Data-HLD-blueviolet?style=flat-square" alt="HLD"></a>
  <a href="https://www.mortality.org"><img src="https://img.shields.io/badge/Data-HMD-5A9BD5?style=flat-square" alt="HMD"></a>
  <a href="https://www.supercentenarians.org"><img src="https://img.shields.io/badge/Data-IDL-8A2BE2?style=flat-square" alt="IDL"></a>
</p>

Master's project in Statistics and Data Science, Université Grenoble Alpes, 2025–2026, supervised by [Jonathan El Methni](https://sites.google.com/view/jonathanelmethni/accueil).

**Stave Icnel Dany Osias · Keevson Judlin Val · Jana Al Jamal · Khadim Fall**

<p align="center">
  <img src="demo.gif" width="650">
</p>

## What we did

We looked at two questions:

1. **How has life expectancy evolved** across countries, sexes and years?
2. **Is there an upper limit to human lifespan?** We estimated it with extreme value theory (EVT), the branch of statistics that models the largest values of a sample.

The first part is mostly data work and visualisation, gathered in an interactive Shiny app. The second part is the statistical core of the project.

## Part I: life expectancy

**Data.** Life expectancy at birth from the Human Life-Table Database (HLD), completed with country-level indicators from the Human Mortality Database (HMD).

**Processing.** We removed duplicates and inconsistent entries, kept country, year, age, sex and life expectancy $e_x$, and matched countries through ISO3 codes, with manual fixes for a few territories (Kosovo, Indian Ocean Territories, Siachen Glacier).

**Analyses.** Distributions by age and sex, the female–male gap over time, cross-country comparisons, choropleth world maps and population pyramids.

## Part II: is there a maximum human lifespan?

**Data.** Validated ages at death of people aged 105 and over in France, from the International Database on Longevity (IDL), years 1906 to 2024. We kept a single country so that the deaths can reasonably be treated as independent and identically distributed, as EVT requires, while keeping a large sample.

Jeanne Calment, who died at 122.45, is far above everyone else, so we ran every analysis with and without her:

| Dataset | Number of deaths | Maximum age |
|---|---|---|
| France, 105+ | 15 054 | 122.45 |
| France, without Jeanne Calment | 15 053 | 118.93 |

**Two methods.**

1. **Peaks over threshold.** We keep the ages above a threshold $u$, chosen with mean residual life and parameter stability plots, and fit a Generalized Pareto distribution by L-moments, which is more robust than maximum likelihood when the shape parameter $\xi$ is close to 0. If $\xi < 0$, the distribution has a finite upper end, estimated by $\hat x^* = u - \hat\sigma/\hat\xi$.
2. **Einmahl & Smeets (2009)**, first used for the ultimate 100 m world record. A moment estimator of the extreme value index $\gamma$ (Dekkers et al., 1989), a number of top observations $k$ chosen to minimise the asymptotic mean squared error, the endpoint $\hat x^* = \hat b_{n/k} - \hat a_{n/k}/\hat\gamma$, and a 95% upper confidence bound.

## Results

| Method | Dataset | Estimated limit (years) | 95% upper bound |
|---|---|---|---|
| GPD + L-moments | France | 129.37 | |
| GPD + L-moments | France without J. Calment | 125.19 | |
| Einmahl & Smeets | France | 127.86 | 132.87 |
| Einmahl & Smeets | France without J. Calment | 125.87 | 129.86 |

Both methods point to a finite limit: about **125–126 years without Jeanne Calment** and **128–129 years with her**. These values fall in the 125–132 range reported in the literature (Weon & Je, 2009; de Beer et al., 2017; Pearce & Raftery, 2021). They depend on the threshold, on the choice of country and on a single exceptional observation, so we read them as estimates, not as a proof of a fixed biological limit.

## Repository

```
data/                          # not included: download from the sources below
  HLD_database.csv
  supercentenaires.xlsx
scripts/
  plot_functions.R             # boxplots, histograms, choropleth maps, time series
  map_utils.R                  # country name → ISO3 mapping
  GPD_Supercentenarians.Rmd    # peaks over threshold + GPD
  EVT_100M.Rmd                 # Einmahl & Smeets method
```

The raw data cannot be redistributed. Download it from [HLD](https://www.lifetable.de), [HMD](https://www.mortality.org) and [IDL](https://www.supercentenarians.org), and place it in `data/`.

## References

- J. H. J. Einmahl, S. G. W. R. Smeets. Ultimate 100m world records through extreme-value theory. *Statistica Neerlandica*, 63(2), 2009. [doi](https://doi.org/10.1111/j.1467-9574.2008.00410.x)
- A. L. M. Dekkers, J. H. J. Einmahl, L. de Haan. A moment estimator for the index of an extreme-value distribution. *Annals of Statistics*, 17(4), 1989.
- B. M. Weon, J. H. Je. Theoretical estimation of maximum human lifespan. *Biogerontology*, 10, 2009.
- J. de Beer, A. Bardoutsos, F. Janssen. Maximum human lifespan may increase to 125 years. *Nature*, 546, 2017.
- M. Pearce, A. E. Raftery. Probabilistic forecasting of maximum human lifespan by 2100. *Demographic Research*, 44(52), 2021.
