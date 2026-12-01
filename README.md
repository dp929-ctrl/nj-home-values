# What Drives Home Values in New Jersey?

*Predicting neighborhood (census tract) home values from public Census data. FIN410 Project 2.*

> **Draft.** Sections marked TODO get written in my own words once the results are in.

## Team
- Dev Patel

## The problem
TODO

## Dataset
| | |
|---|---|
| Source | US Census Bureau, American Community Survey (ACS) 2020–2024 5-year estimates, [Census API](https://api.census.gov/data/2024/acs/acs5); tract locations from the [2024 Census Gazetteer](https://www.census.gov/geographies/reference-files/time-series/geo/gazetteer-files.2024.html) |
| Unit | One row per New Jersey census tract (neighborhood) |
| Size | TODO (rows downloaded / rows kept, from `results/cleaning_summary.txt`) |
| License | Public domain (US federal government data), so the raw files are included in `data/raw/` |

Variables used: median home value (target), median household income, median year built (converted to house age), median rooms, owner-occupied share, population, average household size, county, and straight-line miles to Midtown Manhattan.

## Approach
TODO

## Results
TODO (table copied from `results/metrics.csv`)

## How to reproduce
Developed in Google Colab with Python TODO. Library versions are pinned in `requirements.txt`.

```bash
git clone https://github.com/TODO-username/TODO-repo.git
cd TODO-repo
pip install -r requirements.txt
jupyter nbconvert --to notebook --execute --inplace nj_home_values.ipynb
```

Alternatively, open `nj_home_values.ipynb` in Jupyter, VS Code, or Google Colab and choose **Run All**.

The notebook uses the Census data saved in `data/raw/`, so no internet connection or API key is needed and the numbers match the ones above. To download fresh data from the Census instead, set `REDOWNLOAD = True` in Section 1. No API key is needed; if you have one, set the environment variable `CENSUS_API_KEY` and it will be used.

## Repository layout
```
nj_home_values.ipynb   the whole project, run top to bottom
requirements.txt       pinned library versions
data/raw/              raw Census files, exactly as downloaded
data/processed/        cleaned dataset used for modeling
results/               metrics, figures, cleaning summary
ai_log/                prompts given to the AI agent + my notes
report/                final write-up
slides/                final presentation
```
