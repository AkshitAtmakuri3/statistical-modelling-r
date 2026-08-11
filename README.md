# Statistical Modelling in R

Two regression analyses in R: whether the relationship between alcohol and food spending in households depends on how indebted the household is, and what drives podcast listening figures.

Individual work, 2026.

## Part 1: Household expenditure

Weekly expenditure data for households in England. The headline question is not whether alcohol spending predicts food spending, which is unsurprising, but whether that relationship *changes* with debt burden.

That framing forces an interaction term rather than a bag of main effects, and interactions are where regression write-ups usually go wrong. Two models are fitted and compared: main effects only, then main effects plus an alcohol by debt interaction.

Three choices worth pointing at:

**Mean centring.** Alcohol and debt are mean-centred before the interaction is formed. Without it the main effect coefficients describe the response at zero alcohol and zero debt, which is a household that does not exist, and the coefficients become uninterpretable rather than merely uninteresting.

**Representative levels rather than a coefficient.** An interaction coefficient on its own tells you almost nothing readable. The effect is instead evaluated at the 25th, 50th and 75th percentiles of debt, using `emmeans` over a prediction grid, so the result reads as "at low debt the relationship looks like this, at high debt like this" and is plotted as such.

**Integrity checks before modelling.** Missing values are audited, impossible negative expenditures are checked for, and categorical variables are converted to factors explicitly rather than left to R's defaults.

## Part 2: Podcast listens

Same discipline applied to listener data: distributions inspected on raw data before any filtering, integrity checks run first, then modelling on prepared data.

Checking distributions before cleaning rather than after is deliberate. Cleaning first hides the shape of what you removed, and the shape is usually the thing that tells you whether removal was justified.

## Repository layout

```
r/
  expenditure_and_listener_analysis.Rmd   Full analysis, knits to HTML
data/
  HouseholdExpenditure.csv
  podcast_listens.csv
```

## Running it

Open the `.Rmd` in RStudio and knit, or:

```r
install.packages(c("tidyverse", "emmeans", "kableExtra"))
rmarkdown::render("r/expenditure_and_listener_analysis.Rmd")
```

The data paths are relative, so knit with the repository root as the working directory.

## Stack

R, tidyverse, emmeans, kableExtra, R Markdown.
