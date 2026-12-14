# What Drives Medical Insurance Costs? A Regression Analysis in R

**Kashish Kamble & Sriya Maroju · Spring 2026**

How much do age, BMI, number of children, sex, smoking and region change what people pay for medical insurance? We built a multiple linear regression model in R on 1,338 insurance records, checked its assumptions, and turned the results into plain business advice for an insurer.

**[Read the full report with code and charts → REPORT.md](REPORT.md)**

---

## Key findings

| | |
|---|---|
| **Model fit** | Explains **about 75%** of the variation in charges (adjusted R² = 0.749) |
| **Biggest driver** | **Smoking adds about $23,849 a year**, holding everything else equal |
| **Age** | Each extra year adds about **$257** a year |
| **BMI** | Each extra BMI point adds about **$339** a year |
| **Children** | Each child adds about **$476** a year |
| **Sex** | No meaningful difference once other factors are accounted for (p = 0.69) |
| **Region** | Southeast and Southwest are about **$1,000 lower** than the Northeast; Northwest is not different |

The typical (median) smoker in the data paid **$34,456**, compared with **$7,345** for a non-smoker.

![Charges vs age, BMI, children, and age by smoking status](figures/scatterplots-1.png)

The bottom-right chart shows the story clearly: smokers (red) sit in a separate, much higher band at every age.

---

## The data

- **1,338 people**, one row each, with no missing values
- **Columns:** `age`, `sex`, `bmi`, `children`, `smoker`, `region` (Northeast, Northwest, Southeast, Southwest) and `charges` (yearly medical charges billed by insurance, in US dollars)
- **Source:** the public *Medical Cost Personal Datasets* file, widely shared on Kaggle. The copy used is in [`data/insurance.csv`](data/insurance.csv).

## What we did

1. **Explored the data:** summary statistics, the most common category for each text column, histograms and box plots of charges, and charges broken down by smoking, sex and region.
2. **Looked for outliers** with the IQR rule: 139 records (10.4%) have unusually high charges. We kept them, because they're real, expensive patients, not data errors.
3. **Built the model:** `charges ~ age + bmi + children + sex + smoker + region`
4. **Checked the model's assumptions:**
   - **Normality:** 96.7% of standardized residuals fall within ±2.5 (Q-Q plot).
   - **Constant variance:** the Breusch-Pagan test finds heteroscedasticity (BP = 121.7, p < 0.001), meaning the errors spread out more for expensive patients. We report this openly as a limitation.
   - **Multicollinearity:** all VIF values are about 1.0–1.1, so the predictors aren't stepping on each other.
5. **Interpreted every coefficient** in plain dollars and wrote business recommendations.

![Residuals vs fitted values](figures/residuals-vs-fitted-1.png)

## What this means for an insurer

- **Price smoking risk accurately.** It's by far the largest cost driver: in this model, smoking adds as much as about 93 extra years of age would.
- **Invest in prevention.** Programs that help people quit smoking and manage weight target the two factors people can change.
- **Use the model to explain, but be careful predicting.** It's good for understanding what drives costs. Because errors grow for high-cost patients, price quotes for those customers carry more uncertainty.

## Limitations

- Only six predictors: no medical history, income, exercise or pre-existing conditions.
- A straight-line model can miss interactions. For example, smoking combined with high BMI likely costs more than the two separately.
- One dataset of 1,338 people, from a single point in time.

---

## How to run it

1. Install [R](https://cran.r-project.org/) and [RStudio](https://posit.co/download/rstudio-desktop/).
2. Install the packages:
   ```r
   install.packages(c("tidyverse", "lmtest", "car", "rmarkdown"))
   ```
3. Open `insurance_cost_regression.Rmd` in RStudio, with this folder as the working directory, and click **Knit**.

## Files

| File | What it is |
|---|---|
| [`insurance_cost_regression.Rmd`](insurance_cost_regression.Rmd) | The full analysis: R code plus written explanations |
| [`REPORT.md`](REPORT.md) | The knitted report, readable right here on GitHub |
| [`insurance_cost_regression.html`](insurance_cost_regression.html) | The same report as a web page (download to view) |
| [`data/insurance.csv`](data/insurance.csv) | The dataset |
| [`figures/`](figures) | All charts from the report |

**Tools:** R, tidyverse (ggplot2, dplyr), lmtest (Breusch-Pagan test), car (VIF), R Markdown
