Medical Insurance Cost Prediction Model
================
Kashish Kamble , Sriya Maroju
2026-05-04

- [Loading the dataset](#loading-the-dataset)
- [mode of categorical variables](#mode-of-categorical-variables)
- [Boxplot of insurance vs other
  variables](#boxplot-of-insurance-vs-other-variables)
  - [Business Insights](#business-insights)
  - [Limitations](#limitations)
  - [Conclusion](#conclusion)

\#setting up libraries and option

# Loading the dataset

``` r
# load dataset (path is relative to the project folder)
insurance <- read.csv("data/insurance.csv")

# view data
head(insurance)
```

    ##   age    sex    bmi children smoker    region   charges
    ## 1  19 female 27.900        0    yes southwest 16884.924
    ## 2  18   male 33.770        1     no southeast  1725.552
    ## 3  28   male 33.000        3     no southeast  4449.462
    ## 4  33   male 22.705        0     no northwest 21984.471
    ## 5  32   male 28.880        0     no northwest  3866.855
    ## 6  31 female 25.740        0     no southeast  3756.622

``` r
str(insurance)
```

    ## 'data.frame':    1338 obs. of  7 variables:
    ##  $ age     : int  19 18 28 33 32 31 46 37 37 60 ...
    ##  $ sex     : chr  "female" "male" "male" "male" ...
    ##  $ bmi     : num  27.9 33.8 33 22.7 28.9 ...
    ##  $ children: int  0 1 3 0 0 0 1 3 2 0 ...
    ##  $ smoker  : chr  "yes" "no" "no" "no" ...
    ##  $ region  : chr  "southwest" "southeast" "southeast" "northwest" ...
    ##  $ charges : num  16885 1726 4449 21984 3867 ...

``` r
summary(insurance)
```

    ##       age            sex                 bmi           children    
    ##  Min.   :18.00   Length:1338        Min.   :15.96   Min.   :0.000  
    ##  1st Qu.:27.00   Class :character   1st Qu.:26.30   1st Qu.:0.000  
    ##  Median :39.00   Mode  :character   Median :30.40   Median :1.000  
    ##  Mean   :39.21                      Mean   :30.66   Mean   :1.095  
    ##  3rd Qu.:51.00                      3rd Qu.:34.69   3rd Qu.:2.000  
    ##  Max.   :64.00                      Max.   :53.13   Max.   :5.000  
    ##     smoker             region             charges     
    ##  Length:1338        Length:1338        Min.   : 1122  
    ##  Class :character   Class :character   1st Qu.: 4740  
    ##  Mode  :character   Mode  :character   Median : 9382  
    ##                                        Mean   :13270  
    ##                                        3rd Qu.:16640  
    ##                                        Max.   :63770

\#checking missing values in the data

``` r
cat("Missing values in each column:\n")
```

    ## Missing values in each column:

``` r
colSums(is.na(insurance))
```

    ##      age      sex      bmi children   smoker   region  charges 
    ##        0        0        0        0        0        0        0

\#converting categorical variables to factors

``` r
insurance$sex <- as.factor(insurance$sex)
insurance$smoker <- as.factor(insurance$smoker)
insurance$region <- as.factor(insurance$region)

str(insurance)
```

    ## 'data.frame':    1338 obs. of  7 variables:
    ##  $ age     : int  19 18 28 33 32 31 46 37 37 60 ...
    ##  $ sex     : Factor w/ 2 levels "female","male": 1 2 2 2 2 1 1 1 2 1 ...
    ##  $ bmi     : num  27.9 33.8 33 22.7 28.9 ...
    ##  $ children: int  0 1 3 0 0 0 1 3 2 0 ...
    ##  $ smoker  : Factor w/ 2 levels "no","yes": 2 1 1 1 1 1 1 1 1 1 ...
    ##  $ region  : Factor w/ 4 levels "northeast","northwest",..: 4 3 3 2 2 3 3 2 1 2 ...
    ##  $ charges : num  16885 1726 4449 21984 3867 ...

\#Descriptive Analysis

``` r
summary(insurance[, c("age", "bmi", "children", "charges")])
```

    ##       age             bmi           children        charges     
    ##  Min.   :18.00   Min.   :15.96   Min.   :0.000   Min.   : 1122  
    ##  1st Qu.:27.00   1st Qu.:26.30   1st Qu.:0.000   1st Qu.: 4740  
    ##  Median :39.00   Median :30.40   Median :1.000   Median : 9382  
    ##  Mean   :39.21   Mean   :30.66   Mean   :1.095   Mean   :13270  
    ##  3rd Qu.:51.00   3rd Qu.:34.69   3rd Qu.:2.000   3rd Qu.:16640  
    ##  Max.   :64.00   Max.   :53.13   Max.   :5.000   Max.   :63770

# mode of categorical variables

``` r
get_mode <- function(x) {
  ux <- unique(x)
  ux[which.max(tabulate(match(x, ux)))]
}

cat("Mode of sex:", as.character(get_mode(insurance$sex)), "\n")
```

    ## Mode of sex: male

``` r
cat("Mode of smoker:", as.character(get_mode(insurance$smoker)), "\n")
```

    ## Mode of smoker: no

``` r
cat("Mode of region:", as.character(get_mode(insurance$region)), "\n")
```

    ## Mode of region: southeast

\#Exploratory Data Analysis \#Histogram of charges

``` r
ggplot(insurance, aes(x = charges)) +
  geom_histogram(bins = 30, fill = "steelblue", color = "white") +
  labs(
    title = "Distribution of Medical Insurance Charges",
    x = "Charges",
    y = "Frequency"
  ) +
  theme_minimal()
```

![](figures/charges-histogram-1.png)<!-- -->

\#Boxplot of charges

``` r
boxplot(
  insurance$charges,
  main = "Boxplot of Insurance Charges",
  ylab = "Charges",
  col = "lightblue"
)
```

![](figures/charges-boxplot-1.png)<!-- -->

# Boxplot of insurance vs other variables

``` r
par(mfrow = c(2, 2), mar = c(4, 4, 2, 1))

boxplot(insurance$age, main = "Age", ylab = "Years", col = "steelblue")
boxplot(insurance$bmi, main = "BMI", ylab = "BMI", col = "darkgreen")
boxplot(insurance$children, main = "Children", ylab = "Count", col = "orange")
boxplot(insurance$charges, main = "Charges", ylab = "Dollars", col = "coral")
```

![](figures/numeric-boxplots-1.png)<!-- -->

\#charges by categorical values

``` r
par(mfrow = c(1, 3))

boxplot(charges ~ smoker, data = insurance,
        main = "Charges by Smoking Status",
        xlab = "Smoker", ylab = "Charges ($)",
        col = c("lightblue", "salmon"))

boxplot(charges ~ sex, data = insurance,
        main = "Charges by Sex",
        xlab = "Sex", ylab = "Charges ($)",
        col = c("pink", "lightblue"))

boxplot(charges ~ region, data = insurance,
        main = "Charges by Region",
        xlab = "Region", ylab = "Charges ($)",
        col = c("lightgreen", "lightblue", "salmon", "wheat"))
```

![](figures/charges-by-category-1.png)<!-- --> \#Outlier detection using
IQR

``` r
Q1 <- quantile(insurance$charges, 0.25)
Q3 <- quantile(insurance$charges, 0.75)
IQR_val <- Q3 - Q1

lower_bound <- Q1 - 1.5 * IQR_val
upper_bound <- Q3 + 1.5 * IQR_val

outliers <- insurance[insurance$charges < lower_bound | insurance$charges > upper_bound, ]

cat("Number of outliers in charges:", nrow(outliers), "\n")
```

    ## Number of outliers in charges: 139

``` r
cat("Percentage of outliers:", round(nrow(outliers) / nrow(insurance) * 100, 2), "%\n")
```

    ## Percentage of outliers: 10.39 %

``` r
cat("Lower bound:", round(lower_bound, 2), "\n")
```

    ## Lower bound: -13109.15

``` r
cat("Upper bound:", round(upper_bound, 2), "\n")
```

    ## Upper bound: 34489.35

\#Scatterplots

``` r
par(mfrow = c(2, 2), mar = c(4,4,2,1))

plot(insurance$age, insurance$charges,
     main = "Charges vs Age",
     xlab = "Age", ylab = "Charges ($)",
     col = "steelblue", pch = 19, cex = 0.5)
abline(lm(charges ~ age, data = insurance), col = "red", lwd = 2)

plot(insurance$bmi, insurance$charges,
     main = "Charges vs BMI",
     xlab = "BMI", ylab = "Charges ($)",
     col = "darkgreen", pch = 19, cex = 0.5)
abline(lm(charges ~ bmi, data = insurance), col = "red", lwd = 2)

plot(insurance$children, insurance$charges,
     main = "Charges vs Children",
     xlab = "Children", ylab = "Charges ($)",
     col = "orange", pch = 19, cex = 0.5)
abline(lm(charges ~ children, data = insurance), col = "red", lwd = 2)

plot(insurance$age, insurance$charges,
     main = "Charges vs Age by Smoking Status",
     xlab = "Age", ylab = "Charges ($)",
     col = ifelse(insurance$smoker == "yes", "red", "blue"),
     pch = 19, cex = 0.5)

legend("topleft",
       legend = c("Non-Smoker", "Smoker"),
       col = c("blue", "red"),
       pch = 19)
```

![](figures/scatterplots-1.png)<!-- -->

\#linear regression model

``` r
model <- lm(charges ~ age + bmi + children + sex + smoker + region,
                     data = insurance)

summary(model)
```

    ## 
    ## Call:
    ## lm(formula = charges ~ age + bmi + children + sex + smoker + 
    ##     region, data = insurance)
    ## 
    ## Residuals:
    ##      Min       1Q   Median       3Q      Max 
    ## -11304.9  -2848.1   -982.1   1393.9  29992.8 
    ## 
    ## Coefficients:
    ##                 Estimate Std. Error t value Pr(>|t|)    
    ## (Intercept)     -11938.5      987.8 -12.086  < 2e-16 ***
    ## age                256.9       11.9  21.587  < 2e-16 ***
    ## bmi                339.2       28.6  11.860  < 2e-16 ***
    ## children           475.5      137.8   3.451 0.000577 ***
    ## sexmale           -131.3      332.9  -0.394 0.693348    
    ## smokeryes        23848.5      413.1  57.723  < 2e-16 ***
    ## regionnorthwest   -353.0      476.3  -0.741 0.458769    
    ## regionsoutheast  -1035.0      478.7  -2.162 0.030782 *  
    ## regionsouthwest   -960.0      477.9  -2.009 0.044765 *  
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Residual standard error: 6062 on 1329 degrees of freedom
    ## Multiple R-squared:  0.7509, Adjusted R-squared:  0.7494 
    ## F-statistic: 500.8 on 8 and 1329 DF,  p-value: < 2.2e-16

``` r
# Model Performance Interpretation
model_summary1 <- summary(model)

cat("\n--- Model Performance ---\n")
```

    ## 
    ## --- Model Performance ---

``` r
cat("R-squared:", round(model_summary1$r.squared, 4), "\n")
```

    ## R-squared: 0.7509

``` r
cat("Adjusted R-squared:", round(model_summary1$adj.r.squared, 4), "\n")
```

    ## Adjusted R-squared: 0.7494

``` r
cat("\nInterpretation:\n")
```

    ## 
    ## Interpretation:

``` r
cat("This model explains the variation in insurance charges using demographic and health variables.\n")
```

    ## This model explains the variation in insurance charges using demographic and health variables.

``` r
cat("The adjusted R-squared gives a more reliable measure by penalizing unnecessary predictors.\n")
```

    ## The adjusted R-squared gives a more reliable measure by penalizing unnecessary predictors.

\#Q1– Adjusted R-SQUARED of model

``` r
adj_r2 <- summary(model)$adj.r.squared

cat("Adjusted R-squared of model:", round(adj_r2, 4), "\n")
```

    ## Adjusted R-squared of model: 0.7494

``` r
cat("Interpretation: The model explains", round(adj_r2 * 100, 2),
    "% of the variation in insurance charges after adjusting for the number of predictors.\n")
```

    ## Interpretation: The model explains 74.94 % of the variation in insurance charges after adjusting for the number of predictors.

\#Q2– Normal Q-Q Plot of model

``` r
standardized_residuals <- rstandard(model)

qqnorm(standardized_residuals,
       main = "Normal Q-Q Plot of Standardized Residuals (Model)")
qqline(standardized_residuals, col = "red", lwd = 2)
```

![](figures/qq-plot-1.png)<!-- -->

``` r
within_range <- sum(standardized_residuals >= -2.5 & standardized_residuals <= 2.5)

cat("Residuals within [-2.5, 2.5]:", within_range, "out of",
    length(standardized_residuals), "\n")
```

    ## Residuals within [-2.5, 2.5]: 1294 out of 1338

``` r
cat("Percentage:", round(within_range / length(standardized_residuals) * 100, 2), "%\n")
```

    ## Percentage: 96.71 %

\#The Q-Q plot is used to assess whether standardized residuals are
approximately normally distributed.

\#Q3 – Residuals vs Fitted Plot and Breusch-Pagan test

``` r
plot(fitted(model), residuals(model),
     main = "Residuals vs Fitted Values (Model)",
     xlab = "Fitted Values",
     ylab = "Residuals",
     col = "steelblue",
     pch = 19,
     cex = 0.5)

abline(h = 0, col = "red", lwd = 2)
lines(lowess(fitted(model), residuals(model)), col = "darkred", lwd = 2)
```

![](figures/residuals-vs-fitted-1.png)<!-- -->

``` r
bp_test <- bptest(model)

print(bp_test)
```

    ## 
    ##  studentized Breusch-Pagan test
    ## 
    ## data:  model
    ## BP = 121.74, df = 8, p-value < 2.2e-16

``` r
if (bp_test$p.value < 0.05) {
  cat("There is evidence of heteroscedasticity in the model.\n")
} else {
  cat("There is no significant evidence of heteroscedasticity in the model.\n")
}
```

    ## There is evidence of heteroscedasticity in the model.

\#Q4 – Multicollinearity check using VIF

``` r
vif_values <- vif(model)
print(vif_values)
```

    ##              GVIF Df GVIF^(1/(2*Df))
    ## age      1.016822  1        1.008376
    ## bmi      1.106630  1        1.051965
    ## children 1.004011  1        1.002003
    ## sex      1.008900  1        1.004440
    ## smoker   1.012074  1        1.006019
    ## region   1.098893  3        1.015841

``` r
if (all(vif_values < 5)) {
  cat("All VIF values are below 5, so multicollinearity is not a concern.\n")
} else if (all(vif_values < 10)) {
  cat("All VIF values are below 10, so multicollinearity is acceptable.\n")
} else {
  cat("Some VIF values are above 10, so multicollinearity may be a problem.\n")
}
```

    ## All VIF values are below 5, so multicollinearity is not a concern.

\#Interpretation

``` r
cat("\nModel Diagnostics Interpretation:\n")
```

    ## 
    ## Model Diagnostics Interpretation:

``` r
cat("The residual plots help check whether the assumptions of linear regression are reasonably satisfied.\n")
```

    ## The residual plots help check whether the assumptions of linear regression are reasonably satisfied.

``` r
cat("If residuals are randomly scattered around zero, it suggests linearity and constant variance are acceptable.\n")
```

    ## If residuals are randomly scattered around zero, it suggests linearity and constant variance are acceptable.

``` r
cat("The QQ plot helps assess whether residuals are approximately normally distributed.\n")
```

    ## The QQ plot helps assess whether residuals are approximately normally distributed.

``` r
cat("The Breusch-Pagan test evaluates heteroscedasticity, and the VIF values help detect multicollinearity among predictors.\n")
```

    ## The Breusch-Pagan test evaluates heteroscedasticity, and the VIF values help detect multicollinearity among predictors.

``` r
cat("Together, these diagnostics indicate whether the regression model is statistically reliable for inference and prediction.\n")
```

    ## Together, these diagnostics indicate whether the regression model is statistically reliable for inference and prediction.

\#Q5 – FINAL MODEL EQUATION

``` r
coefs <- coef(model)
round(coefs, 4)
```

    ##     (Intercept)             age             bmi        children         sexmale 
    ##     -11938.5386        256.8564        339.1935        475.5005       -131.3144 
    ##       smokeryes regionnorthwest regionsoutheast regionsouthwest 
    ##      23848.5345       -352.9639      -1035.0220       -960.0510

\#Q6 – Interpretation of Model Coefficients

``` r
coefs <- coef(model)

cat("1. Age: Holding all other variables constant, each additional year of age is associated with an increase of about $",
    round(coefs["age"], 2), " in annual insurance charges.\n\n", sep = "")
```

    ## 1. Age: Holding all other variables constant, each additional year of age is associated with an increase of about $256.86 in annual insurance charges.

``` r
cat("2. BMI: Holding all other variables constant, each one-unit increase in BMI is associated with an increase of about $",
    round(coefs["bmi"], 2), " in annual insurance charges.\n\n", sep = "")
```

    ## 2. BMI: Holding all other variables constant, each one-unit increase in BMI is associated with an increase of about $339.19 in annual insurance charges.

``` r
cat("3. Children: Holding all other variables constant, each additional child is associated with an increase of about $",
    round(coefs["children"], 2), " in annual insurance charges.\n\n", sep = "")
```

    ## 3. Children: Holding all other variables constant, each additional child is associated with an increase of about $475.5 in annual insurance charges.

``` r
cat("4. Sex (Male vs Female): Holding all other variables constant, males are expected to have about $",
    round(abs(coefs["sexmale"]), 2), ifelse(coefs["sexmale"] < 0, " lower", " higher"),
    " annual insurance charges than females.\n\n", sep = "")
```

    ## 4. Sex (Male vs Female): Holding all other variables constant, males are expected to have about $131.31 lower annual insurance charges than females.

``` r
cat("5. Smoker (Yes vs No): Holding all other variables constant, smokers are expected to have about $",
    round(coefs["smokeryes"], 2), " higher annual insurance charges than non-smokers.\n\n", sep = "")
```

    ## 5. Smoker (Yes vs No): Holding all other variables constant, smokers are expected to have about $23848.53 higher annual insurance charges than non-smokers.

``` r
cat("6. Region Northwest vs Northeast: Holding all other variables constant, the Northwest region is associated with about $",
    round(abs(coefs["regionnorthwest"]), 2), ifelse(coefs["regionnorthwest"] < 0, " lower", " higher"),
    " annual insurance charges than the Northeast.\n\n", sep = "")
```

    ## 6. Region Northwest vs Northeast: Holding all other variables constant, the Northwest region is associated with about $352.96 lower annual insurance charges than the Northeast.

``` r
cat("7. Region Southeast vs Northeast: Holding all other variables constant, the Southeast region is associated with about $",
    round(abs(coefs["regionsoutheast"]), 2), ifelse(coefs["regionsoutheast"] < 0, " lower", " higher"),
    " annual insurance charges than the Northeast.\n\n", sep = "")
```

    ## 7. Region Southeast vs Northeast: Holding all other variables constant, the Southeast region is associated with about $1035.02 lower annual insurance charges than the Northeast.

``` r
cat("8. Region Southwest vs Northeast: Holding all other variables constant, the Southwest region is associated with about $",
    round(abs(coefs["regionsouthwest"]), 2), ifelse(coefs["regionsouthwest"] < 0, " lower", " higher"),
    " annual insurance charges than the Northeast.\n", sep = "")
```

    ## 8. Region Southwest vs Northeast: Holding all other variables constant, the Southwest region is associated with about $960.05 lower annual insurance charges than the Northeast.

\#Key Insights

``` r
cat("Key Insights:\n")
```

    ## Key Insights:

``` r
cat("• Smoking is the strongest predictor of insurance charges.\n")
```

    ## <U+2022> Smoking is the strongest predictor of insurance charges.

``` r
cat("• Age and BMI also have meaningful positive relationships with charges.\n")
```

    ## <U+2022> Age and BMI also have meaningful positive relationships with charges.

``` r
cat("• The original multiple linear regression model explains about 74.94% of the variation in insurance charges.\n")
```

    ## <U+2022> The original multiple linear regression model explains about 74.94% of the variation in insurance charges.

``` r
cat("• Regional and gender differences exist, but their effects are smaller than smoking, age, and BMI.\n")
```

    ## <U+2022> Regional and gender differences exist, but their effects are smaller than smoking, age, and BMI.

## Business Insights

The regression results provide useful business insights for insurance
pricing and risk management. First, smoking appears to be one of the
strongest drivers of medical charges, indicating that individuals with
smoking habits are associated with substantially higher healthcare
costs. This suggests that insurance providers may need to apply more
accurate risk-based premium strategies for such policyholders.

Second, BMI and age also contribute positively to insurance expenses,
which indicates that older individuals and those with higher body mass
index are more likely to generate higher medical costs. This can help
insurers design targeted wellness and preventive healthcare programs for
high-risk customer groups.

Third, demographic and health-related variables can help firms improve
cost prediction and pricing accuracy. Better prediction models allow
insurers to reduce uncertainty, manage claim risk more effectively, and
make more informed decisions in policy design.

Overall, the model shows that customer lifestyle and health
characteristics play a critical role in determining insurance charges,
making predictive analytics valuable for both operational and strategic
decision-making in the insurance industry.

## Limitations

This analysis has a few limitations. First, the dataset includes only a
limited set of predictors such as age, BMI, smoking status, sex, and
region, while other potentially important variables such as medical
history, exercise habits, income, and pre-existing conditions are not
included.

Second, the regression model assumes a linear relationship between
predictors and insurance charges. In reality, medical costs may be
influenced by more complex non-linear interactions that are not fully
captured by a simple linear model.

Third, the dataset size is relatively limited, which may restrict the
generalizability of the findings to broader populations. The model may
perform differently when applied to larger or more diverse datasets.

Finally, the analysis is based on historical data, so the relationships
identified may not fully reflect future changes in healthcare pricing,
inflation, or insurance policies.

\#Recommendations

``` r
cat("Recommendations:\n")
```

    ## Recommendations:

``` r
cat("• Insurance companies should focus on smoking-related risk because smoking has the largest effect on charges.\n")
```

    ## <U+2022> Insurance companies should focus on smoking-related risk because smoking has the largest effect on charges.

``` r
cat("• Preventive health programs that encourage healthy BMI and lifestyle choices may help reduce future costs.\n")
```

    ## <U+2022> Preventive health programs that encourage healthy BMI and lifestyle choices may help reduce future costs.

``` r
cat("• The original regression model is useful for interpretation, but heteroscedasticity should be noted as a limitation.\n")
```

    ## <U+2022> The original regression model is useful for interpretation, but heteroscedasticity should be noted as a limitation.

``` r
cat("• Future models could include variables such as medical history, exercise habits, and occupation to improve predictive accuracy.\n")
```

    ## <U+2022> Future models could include variables such as medical history, exercise habits, and occupation to improve predictive accuracy.

\#Appendix - for first 100 Observations

``` r
head(insurance, 100)
```

    ##     age    sex    bmi children smoker    region   charges
    ## 1    19 female 27.900        0    yes southwest 16884.924
    ## 2    18   male 33.770        1     no southeast  1725.552
    ## 3    28   male 33.000        3     no southeast  4449.462
    ## 4    33   male 22.705        0     no northwest 21984.471
    ## 5    32   male 28.880        0     no northwest  3866.855
    ## 6    31 female 25.740        0     no southeast  3756.622
    ## 7    46 female 33.440        1     no southeast  8240.590
    ## 8    37 female 27.740        3     no northwest  7281.506
    ## 9    37   male 29.830        2     no northeast  6406.411
    ## 10   60 female 25.840        0     no northwest 28923.137
    ## 11   25   male 26.220        0     no northeast  2721.321
    ## 12   62 female 26.290        0    yes southeast 27808.725
    ## 13   23   male 34.400        0     no southwest  1826.843
    ## 14   56 female 39.820        0     no southeast 11090.718
    ## 15   27   male 42.130        0    yes southeast 39611.758
    ## 16   19   male 24.600        1     no southwest  1837.237
    ## 17   52 female 30.780        1     no northeast 10797.336
    ## 18   23   male 23.845        0     no northeast  2395.172
    ## 19   56   male 40.300        0     no southwest 10602.385
    ## 20   30   male 35.300        0    yes southwest 36837.467
    ## 21   60 female 36.005        0     no northeast 13228.847
    ## 22   30 female 32.400        1     no southwest  4149.736
    ## 23   18   male 34.100        0     no southeast  1137.011
    ## 24   34 female 31.920        1    yes northeast 37701.877
    ## 25   37   male 28.025        2     no northwest  6203.902
    ## 26   59 female 27.720        3     no southeast 14001.134
    ## 27   63 female 23.085        0     no northeast 14451.835
    ## 28   55 female 32.775        2     no northwest 12268.632
    ## 29   23   male 17.385        1     no northwest  2775.192
    ## 30   31   male 36.300        2    yes southwest 38711.000
    ## 31   22   male 35.600        0    yes southwest 35585.576
    ## 32   18 female 26.315        0     no northeast  2198.190
    ## 33   19 female 28.600        5     no southwest  4687.797
    ## 34   63   male 28.310        0     no northwest 13770.098
    ## 35   28   male 36.400        1    yes southwest 51194.559
    ## 36   19   male 20.425        0     no northwest  1625.434
    ## 37   62 female 32.965        3     no northwest 15612.193
    ## 38   26   male 20.800        0     no southwest  2302.300
    ## 39   35   male 36.670        1    yes northeast 39774.276
    ## 40   60   male 39.900        0    yes southwest 48173.361
    ## 41   24 female 26.600        0     no northeast  3046.062
    ## 42   31 female 36.630        2     no southeast  4949.759
    ## 43   41   male 21.780        1     no southeast  6272.477
    ## 44   37 female 30.800        2     no southeast  6313.759
    ## 45   38   male 37.050        1     no northeast  6079.672
    ## 46   55   male 37.300        0     no southwest 20630.284
    ## 47   18 female 38.665        2     no northeast  3393.356
    ## 48   28 female 34.770        0     no northwest  3556.922
    ## 49   60 female 24.530        0     no southeast 12629.897
    ## 50   36   male 35.200        1    yes southeast 38709.176
    ## 51   18 female 35.625        0     no northeast  2211.131
    ## 52   21 female 33.630        2     no northwest  3579.829
    ## 53   48   male 28.000        1    yes southwest 23568.272
    ## 54   36   male 34.430        0    yes southeast 37742.576
    ## 55   40 female 28.690        3     no northwest  8059.679
    ## 56   58   male 36.955        2    yes northwest 47496.494
    ## 57   58 female 31.825        2     no northeast 13607.369
    ## 58   18   male 31.680        2    yes southeast 34303.167
    ## 59   53 female 22.880        1    yes southeast 23244.790
    ## 60   34 female 37.335        2     no northwest  5989.524
    ## 61   43   male 27.360        3     no northeast  8606.217
    ## 62   25   male 33.660        4     no southeast  4504.662
    ## 63   64   male 24.700        1     no northwest 30166.618
    ## 64   28 female 25.935        1     no northwest  4133.642
    ## 65   20 female 22.420        0    yes northwest 14711.744
    ## 66   19 female 28.900        0     no southwest  1743.214
    ## 67   61 female 39.100        2     no southwest 14235.072
    ## 68   40   male 26.315        1     no northwest  6389.378
    ## 69   40 female 36.190        0     no southeast  5920.104
    ## 70   28   male 23.980        3    yes southeast 17663.144
    ## 71   27 female 24.750        0    yes southeast 16577.780
    ## 72   31   male 28.500        5     no northeast  6799.458
    ## 73   53 female 28.100        3     no southwest 11741.726
    ## 74   58   male 32.010        1     no southeast 11946.626
    ## 75   44   male 27.400        2     no southwest  7726.854
    ## 76   57   male 34.010        0     no northwest 11356.661
    ## 77   29 female 29.590        1     no southeast  3947.413
    ## 78   21   male 35.530        0     no southeast  1532.470
    ## 79   22 female 39.805        0     no northeast  2755.021
    ## 80   41 female 32.965        0     no northwest  6571.024
    ## 81   31   male 26.885        1     no northeast  4441.213
    ## 82   45 female 38.285        0     no northeast  7935.291
    ## 83   22   male 37.620        1    yes southeast 37165.164
    ## 84   48 female 41.230        4     no northwest 11033.662
    ## 85   37 female 34.800        2    yes southwest 39836.519
    ## 86   45   male 22.895        2    yes northwest 21098.554
    ## 87   57 female 31.160        0    yes northwest 43578.939
    ## 88   56 female 27.200        0     no southwest 11073.176
    ## 89   46 female 27.740        0     no northwest  8026.667
    ## 90   55 female 26.980        0     no northwest 11082.577
    ## 91   21 female 39.490        0     no southeast  2026.974
    ## 92   53 female 24.795        1     no northwest 10942.132
    ## 93   59   male 29.830        3    yes northeast 30184.937
    ## 94   35   male 34.770        2     no northwest  5729.005
    ## 95   64 female 31.300        2    yes southwest 47291.055
    ## 96   28 female 37.620        1     no southeast  3766.884
    ## 97   54 female 30.800        3     no southwest 12105.320
    ## 98   55   male 38.280        0     no southeast 10226.284
    ## 99   56   male 19.950        0    yes northeast 22412.648
    ## 100  38   male 19.300        0    yes southwest 15820.699

## Conclusion

This project developed a multiple linear regression model to predict
medical insurance charges using demographic and lifestyle-related
variables. The analysis showed that factors such as smoking status, BMI,
age, and other personal characteristics significantly influence
insurance costs.

The findings suggest that smoking is one of the most important
predictors of higher medical charges, while BMI and age also have a
meaningful positive effect. These results highlight how predictive
analytics can help insurance companies better understand customer risk
profiles and improve pricing decisions.

In addition to building the model, diagnostic tests were conducted to
evaluate the validity of regression assumptions. These checks improve
confidence in the reliability of the model and its interpretation.

Overall, this project demonstrates that data analytics can be
effectively applied in the healthcare insurance domain to support cost
prediction, risk assessment, and business decision-making. With
additional variables and more advanced modeling techniques, future work
could further improve predictive performance and practical usefulness.

``` r
# model
adj_r2_final <- summary(model)$adj.r.squared

cat("Adjusted R-squared of model:", round(adj_r2_final, 4), "\n")
```

    ## Adjusted R-squared of model: 0.7494

``` r
cat("Interpretation: The final model explains", round(adj_r2_final * 100, 2),
    "% of the variation in insurance charges after adjusting for the number of predictors.\n")
```

    ## Interpretation: The final model explains 74.94 % of the variation in insurance charges after adjusting for the number of predictors.
