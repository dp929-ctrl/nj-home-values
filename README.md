# What Drives Home Values in New Jersey?

*Predicting neighborhood (census tract) home values from public U.S. Census data. FIN410 Project 2 (Data Mining \& Machine Learning).*

## Team

* Dev Patel

## The problem

Home values in New Jersey can vary significantly between neighborhoods just a few miles apart. What explains these differences? Since a home is one of the largest purchases most people will make, understanding the factors behind housing prices is an interesting question I wanted to examine. For this project, I used publicly available U.S. Census data to study New Jersey neighborhoods, represented by census tracts.

The project focused on two questions:

1. How accurately can I predict neighborhood home values using Census data?
2. Which factors matter most?

My original success target was an R² score of at least 0.70. I also aimed to outperform a basic average-value prediction, produce repeatable results, and identify the three most important features.

## Dataset

|||
|-|-|
|Source|U.S. Census Bureau, American Community Survey (ACS) 2020–2024 five-year estimates, downloaded from the [ACS Summary File](https://www.census.gov/programs-surveys/acs/data/summary-file.html) (tables B25077, B19013, B25035, B25018, B25003, B01003, B25010). Tract locations from the [2024 Census Gazetteer files](https://www2.census.gov/geo/docs/maps-data/data/gazetteer/2024_Gazetteer/).|
|Unit|One row per New Jersey census tract (neighborhood)|
|Size|2,181 tracts downloaded; 2,108 kept after cleaning (64 had no home value, 9 were missing a feature). See `results/cleaning\_summary.txt`.|
|Target|Median value of owner-occupied homes (table B25077)|
|Features (8)|Median household income, miles to Manhattan (straight-line distance to the Empire State Building), average household size, median rooms, % owner-occupied, county, population, house age (from median year built)|
|License|Public domain (U.S. federal government data), so the raw files are included in `data/raw/`|

Note: the Census caps some values for privacy. 7 tracts have home values at the 2 million+ cap and 41 have incomes at the 250,000+ cap. They were kept so the most expensive neighborhoods are not removed.

## Approach

I developed three models: a baseline that predicts the average home value, linear regression, and random forest. The random forest uses 300 decision trees to identify more complex patterns and relationships between features. I split the data into 80% training (1,686 neighborhoods) and 20% testing (422 neighborhoods), using a fixed random seed of 42. I used five-fold cross-validation on the training data to select the final model, keeping the test set separate for the final evaluation. This helped prevent the test results from influencing model selection. I also used permutation importance to rank the features. This method measures how much the model's R² decreases when individual features are randomly shuffled, showing which information the model relies on most.

Everything runs in one notebook, `nj\_home\_values.ipynb`:

|Section|What it does|
|-|-|
|0|Setup: imports, folders, random seed (42), library versions|
|1|Download the Census files (skipped when the saved copies in `data/raw/` exist)|
|2|Clean the data and build the features; saves `data/processed/nj\_tracts\_clean.csv`|
|3|Explore the data (figures 1–4)|
|4|Train the three models and score them with 5-fold cross-validation|
|5|Evaluate on the test set: scorecard, predictions, feature importance, errors by price band, log-price experiment, and the split check with 20 other seeds|
|6|Conclusion: answers both questions and saves `results/conclusion\_summary.txt`|

## Results

CV = 5-fold cross-validation on the training data. Test = the 422 held-out neighborhoods. From `results/metrics.csv`.

|Model|CV R² (mean ± std)|Test R²|Test RMSE (USD)|Test MAE (USD)|
|-|-|-|-|-|
|Baseline (predict the average)|-0.002 ± 0.002|-0.002|247,553|165,073|
|Linear regression|0.691 ± 0.023|0.616|153,240|91,864|
|**Random forest (final model)**|**0.737 ± 0.032**|**0.631**|**150,271**|**84,812**|

The random forest achieved the strongest results, with a cross-validation R² of 0.737, exceeding my original target of 0.70. However, its final test R² was 0.631, falling short of the target. Its median percentage error was about 12%, and 60% of neighborhoods were predicted within 15% of their actual home value.

**Top drivers** (drop in test R² when the feature is shuffled, `results/feature\_importance.csv`): median income (0.948), miles to Manhattan (0.252), and household size (0.140). House age had almost no impact (0.004) once the other features were considered.

**Split check** (`results/split\_sensitivity.csv`): the train/test split was random but fixed (seed 42) so the results are reproducible. Repeating it with 20 other seeds gave an average test R² of 0.701 (range 0.607 to 0.771), with 10 of 20 splits meeting the 0.70 target. Across other splits, the model averages right at the target, so the result is borderline rather than a clear failure.

**Main limitation:** the model struggled most with expensive communities and shore towns. The 13 test neighborhoods worth 1 million+ (3% of the test set) caused 52% of the squared error, and all 13 were underpredicted.

`results/conclusion\_summary.txt` has all of these answers in one short file.

## How to reproduce

Requires Python 3.13 (developed in Google Colab on Python 3.13.18). Library versions are pinned in `requirements.txt`. The full run takes about 1–2 minutes.



bash

git clone https://github.com/dp929-ctrl/nj-home-values.git

cd nj-home-values

python -m venv .venv

source .venv/bin/activate          # Windows: .venv\\Scripts\\activate

pip install -r requirements.txt

jupyter nbconvert --to notebook --execute --inplace nj\_home\_values.ipynb



Alternatively, open `nj\_home\_values.ipynb` in Jupyter or VS Code and choose **Run All**.

* **Single entry point:** the notebook runs top to bottom and recreates every file in `data/processed/` and `results/`.
* **Same numbers every time:** all randomness uses fixed seeds (42), all paths are relative to the repository folder, and the notebook reads the Census files saved in `data/raw/`, so no internet connection is needed.
* **No API keys:** the data comes from public Census file downloads, so no API keys, accounts or secrets are used anywhere in this project. (The Census API began requiring a key in May 2026, which is why the project downloads the public files instead.)
* **Fresh download (optional):** set `REDOWNLOAD = True` in Section 1 to download new copies from the Census instead of using the saved files.

## Repository layout


nj\_home\_values.ipynb   the whole project, run top to bottom (Sections 0–6)
requirements.txt       pinned library versions
data/raw/              raw Census files, exactly as downloaded
data/processed/        cleaned dataset used for modeling (2,108 tracts)
results/               metrics, predictions, feature importance, split check, summaries
results/figures/       figures 1–7 made by the notebook
report/                final report (PDF, 4 pages)
slides/                final presentation
ai\_log/                prompts given to the AI assistant, with notes on what I kept and fixed


