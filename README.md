# Global Emissions and Temperature (1950-2024)

A 75-year exploratory analysis of country-level CO₂ emissions, greenhouse gases and mean surface temperatures, with comparisons by source, geography, climate normals and time-series correlation.

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white) ![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg) [![Kaggle](https://img.shields.io/badge/Kaggle-Notebook-20BEFF?logo=kaggle&logoColor=white)](https://www.kaggle.com/code/lucalullo/global-emissions-and-temperature-1950-2024)

[Kaggle notebook](https://www.kaggle.com/code/lucalullo/global-emissions-and-temperature-1950-2024) · [GitHub repository](https://github.com/lucalullo/global-emissions-and-temperature-1950-2024) · [Original notebook](global-emissions-and-temperature-1950-2024.ipynb)

[![CO₂ and greenhouse gas emissions increased from 1950 to 2024; the country-mean difference between 30-year temperature normals is +0.78°C. Correlations weaken after differencing.](project-infographic.png)](project-infographic.png)

[View full-size infographic](project-infographic.png)

## Overview

The notebook combines three country-level datasets to examine the evolution and geographic distribution of emissions and temperatures. It separates annual endpoint comparisons from 30-year climate normals and contrasts correlations on levels with correlations on first differences.

## Methodology

- Inspect three datasets: 199 countries for CO₂ and GHG, and 196 for temperature (saved cell 6).
- Sum available national emission values by year; calculate the unweighted arithmetic mean of national mean temperatures.
- Compare coal, oil, gas and cement emissions, country totals, per-capita figures and shares of total emissions.
- Compare 1951-1980 and 1991-2020 country-level climate normals, and visualize geographic patterns.
- Compute Pearson correlations on levels and first differences, and apply the Augmented Dickey-Fuller test to the level series.
- Compare territorial and consumption-based CO₂ for the latest available consumption year, 2023.

```text
Three country-level datasets
    → Annual aggregation + country comparisons
    → 30-year climate normals + first differences
    → Descriptive interpretation
```

## Observed results

The following values come from the saved notebook outputs, not a new data extraction.

| Indicator | Earlier value | Later value | Change |
| --- | ---: | ---: | ---: |
| CO₂ emissions total (MtCO₂) | 5,792 (1950) | 37,393 (2024) | +545.6% |
| GHG emissions total (MtCO₂eq) | 17,040 (1950) | 54,412 (2024) | +219.3% |
| Unweighted mean of national mean temperatures | 18.69°C (1950) | 20.34°C (2024) | +1.65°C |
| Mean country-level temperature difference between 30-year normals | 1951-1980 | 1991-2020 | +0.78°C |

Among the analyzed countries, Mongolia records the largest difference between the two 30-year normals (+1.48°C). Natural gas CO₂ emissions grow from about 353 to 8,009 MtCO₂, the largest relative increase among the four sources studied. In the 2023 territorial/consumption comparison, Italy has 312.3 MtCO₂ territorial versus 429.0 MtCO₂ consumption-based (+37.4%), among countries meeting the notebook's filter.

| Pearson correlation with temperature | Annual levels | First differences |
| --- | ---: | ---: |
| CO₂ | 0.895 | -0.154 |
| GHG | 0.889 | -0.093 |

The level-series ADF p-values are 0.975, 0.872 and 0.999 for CO₂, GHG and temperature respectively. The test does not reject a unit root at the 5% level. The strong level correlations weaken after differencing; these exploratory results do not isolate causal effects or test a physical climate model.

Evidence: cells 6, 10, 14-18, 23, 31 and 34-36 (one-based notebook positions).

## Getting started

### Requirements

Python 3, Jupyter, pandas, NumPy, Matplotlib, Seaborn, Plotly and statsmodels.

For local study, install the main dependencies in a suitable Python environment:

```bash
python -m pip install jupyter pandas numpy matplotlib seaborn plotly statsmodels
```

### Data and execution

Attach the three Kaggle datasets:
- [Global CO₂ Emissions by Country (1950-2024)](https://www.kaggle.com/datasets/lucalullo/global-co2-emissions-by-country-1950-2024)
- [Global GHG Emissions by Country (1950-2024)](https://www.kaggle.com/datasets/lucalullo/global-ghg-gas-emissions-by-country-1950-2024)
- [Global Mean Temperature by Country (1950-2024)](https://www.kaggle.com/datasets/lucalullo/global-mean-temperature-by-country-1950-2024)

The notebook reads their CSVs under `/kaggle/input/datasets/lucalullo/`. Dataset files are not included. Plotly outputs may render differently or require a compatible renderer in a local notebook environment.

For the hosted environment, open the Kaggle notebook linked above. For local study, start Jupyter in the project directory:

```bash
jupyter notebook
```

Open [global-emissions-and-temperature-1950-2024.ipynb](global-emissions-and-temperature-1950-2024.ipynb). If paths, dependencies or runtime settings need adjustment, use a separate working copy. Keep the archived export unchanged.

## Repository structure

```text
global-emissions-and-temperature-1950-2024/
├── README.md
├── project-infographic.png
├── global-emissions-and-temperature-1950-2024.ipynb
├── .gitignore
└── LICENSE
```

## Documentation

- [Project infographic](project-infographic.png) - visual overview, results and interpretation.
- [Original notebook](global-emissions-and-temperature-1950-2024.ipynb) - archived implementation and saved outputs. Cell references in this README and infographic use one-based notebook positions, including Markdown cells. The Kaggle link may show a newer revision unless a specific version is linked.

## Limitations

- Annual sums depend on the national records available; coverage and source definitions matter. Recent estimates may be provisional.
- The temperature aggregate is an unweighted mean of national means, not an area-weighted global temperature anomaly or a pre-industrial baseline.
- Endpoint changes and 30-year-normal differences measure different quantities; do not treat them as equivalent.
- Levels share strong time trends; first differences and ADF tests are descriptive diagnostics and neither establish nor refute physical causality.
- Territorial and consumption-based emissions describe different accounting boundaries; the latest consumption comparison uses 2023, not 2024.

## Project status

Archived notebook experiment. The repository preserves the original Kaggle export, including its code, metadata and saved outputs. The documentation describes the archived run; it does not report a new experiment.

## Related projects

- [Italy Water Losses & Global AI Water Use](https://github.com/lucalullo/italy-water-losses-global-ai-water-use-analysis)
- [Italian Justice System Workload](https://github.com/lucalullo/italian-justice-system-analysis)

## License

This repository is licensed under the [MIT License](LICENSE). Third-party datasets and dependencies are subject to their respective terms.

## Author

Created by [Luca Lullo](https://github.com/lucalullo).

[Portfolio](https://www.lucalullo.dev/) · [Kaggle](https://www.kaggle.com/lucalullo) · [GitHub](https://github.com/lucalullo)
