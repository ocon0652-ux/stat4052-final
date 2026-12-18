# STAT 4052 Final Project: Predicting MLB Hitter Salaries

This project predicts the yearly salary of Major League Baseball hitters from their season statistics and career experience, and compares lasso, a generalized additive model (GAM), and a random forest on a held-out test set.

## Data
Lahman Baseball Database, accessed through the R package `Lahman` (version 14.0-0). Seasons 2010-2016, hitters with at least 100 at-bats (2,551 player-seasons).

Friendly M, Dalzell C, Monkman M, Murphy D (2026). Lahman: Sean 'Lahman' Baseball Database. R package version 14.0-0. https://CRAN.R-project.org/package=Lahman

## Where things are
- STAT4052.finalproject.Rmd: all analysis code, in named chunks:
  - `prep`: data preparation and 70/30 train/test split
  - `boxcox`: histograms, Box-Cox analysis, correlations
  - `lasso`: lasso regression
  - `gam`: generalized additive model
  - `rf`: random forest (log and raw response)
  - `compare`: test-set comparison table and plots
- `data/`: saved train/test split (`split.rds`) and model predictions (`pred_*.rds`)
- `report/`: figures and the results table (`test_results.csv`)

## How to run
1. Download the repository and open the `.Rmd` in RStudio with the repository folder as the working directory.
2. Install the packages: `tidyverse`, `Lahman`, `MASS`, `glmnet`, `mgcv`, `ranger`.
3. Run the chunks in order (or knit the file). The random seed is set to 4052 for reproducibility.
