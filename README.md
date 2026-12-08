# Predicting Intensive Gambling Behavior Using Static and Temporal Behavioral Features

DS 340W research project examining whether temporal behavioral features improve prediction of later intensive gambling behavior beyond static aggregate features.

## Software Requirements
R (version 4.6.2 recommended)
RStudio
Git or GitHub Desktop
Internet access for package restoration
Pandoc (normally included with RStudio)

The original experiment was performed using R 4.6.2 on Windows 11.
## Project Files

- `novel_analysis.Rmd` - Complete reproducible analysis and modeling code.
- `novel_analysis.html` - Rendered version of the analysis including tables and figures.
- `calcdata/` - Five SatoshiDice datasets used in the experiment.
- `renv.lock` - Exact R package environment used for the analysis.
- `sessionInfo.txt` - R and system information from the original experiment.

## Models

The project compares three feature representations:

- Static behavioral features
- Temporal behavioral features
- Combined static and temporal features

Three predictive models are evaluated:

- Logistic Regression
- Random Forest
- XGBoost

SHAP values are used to interpret the Combined XGBoost model.

## Reproducing the Analysis

1. Clone this repository.
git clone https://github.com/saathviksuresh/DS340W_Gambling_Risk_Novel_Implementation.git
3. Open `Novel_Implementation.Rproj` in RStudio.
4. Verify the Dataset and Working Directory

Execute the following commands in the RStudio console:

```r
getwd()
list.files("calcdata")
length(list.files("calcdata", pattern = "\\.csv$"))
```

The working directory should correspond to the cloned repository, and the calcdata folder should contain five CSV files.
Verify that the first dataset can be loaded successfully:

```r
test_data <- read.csv(
  "calcdata/satoshidice_bets_matched__2012-05-02_to_2012-05-22_clean.csv"
)

dim(test_data)
```
5. Install the `renv` package if necessary:

   `install.packages("renv")`

6. Restore the package environment:

   `renv::restore()`

7. Open `novel_analysis.Rmd`.
9. Knit the document from top to bottom.

## Dataset Source

https://zenodo.org/records/5600259

## Parent Paper Implementation

https://github.com/sampaat/problem_gambler_prediction
