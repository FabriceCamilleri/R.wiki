# Analysis of variance

Y=XB+U with U gaussian

### Creation of the X
`X=matrix(data=c(rep(1,500), c(rep(1,110), rep(0,390)), c(rep(0,110), rep(1,130), rep(0,260)), c(rep(0,240), rep(1,140), rep(0, 120)), c(rep(0,380), rep(1, 120))), ncol=5)`

### Creation of B
`B=matrix(data=c(5, 1.2, 0.8, 1.25, 0.75), ncol=1)`

### Creation of Y
`Y=X%x%B+rnorm(500)`

Creation of the factor vector
`F=factor(c(rep(1,110), rep(2, 130), rep(3, 140), rep(4, 120)))`

### Visualization of the boxplots
`boxplot(Y~F)`

### Variance analysis
`VA=lm(Y~F)`

`Call:`
`lm(formula = Y ~ F)`

`Residuals:`
     `Min       1Q   Median       3Q      Max `
`-3.06918 -0.74097 -0.00008  0.69642  2.95773 `

`Coefficients:`
            `Estimate Std. Error t value Pr(>|t|)    `
`(Intercept)  6.33417    0.09937  63.746  < 2e-16 ***`
`F2          -0.60534    0.13501  -4.484 9.12e-06 ***`
`F3           0.04468    0.13278   0.336 0.736649    `
`F4          -0.52287    0.13757  -3.801 0.000162 ***`
`---`
`Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1`

`Residual standard error: 1.042 on 496 degrees of freedom`
`Multiple R-squared:  0.07579,   Adjusted R-squared:  0.0702 `
`F-statistic: 13.56 on 3 and 496 DF,  p-value: 1.629e-08`

Here we can can see the column 2 of X, corresponding to the F1 factor has been deleted. This is the way to get a matrix of full rank, and thus to be able to reverse it. So we don't have any F1. 



### Fisher text (ANOVA)
`anova(VA)`

doable as we are in the gaussian framework

`Analysis of Variance Table`

`Response: Y`
           `Df Sum Sq Mean Sq F value    Pr(>F)    `
`F           3  44.17 14.7248  13.558 1.629e-08 ***`
`Residuals 496 538.70  1.0861                      `
`---`
`Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1`

This is a fisher test:
- H0: the factors have no influcences on Y
- H1: at least one factor has an influence on Y

- if the p-value is very small (in general smaller than 5%) we reject H0.
- if the p-value is big (in general greater than 5%) we cannot reject H0.

### Tukey test
`ANOVA=aov(FA`)
`TUKEY <- TukeyHSD(x=ANOVA, 'F', conf.level=0.95)`

`  Tukey multiple comparisons of means`
    `95% family-wise confidence level`

`Fit: aov(formula = FA)`

`$F`
           `diff        lwr        upr     p adj`
`2-1 -0.60533972 -0.9533663 -0.2573131 0.0000538`
`3-1  0.04467914 -0.2976032  0.3869615 0.9868663`
`4-1 -0.52287298 -0.8774837 -0.1682623 0.0009298`
`3-2  0.65001886  0.3228130  0.9772247 0.0000026`
`4-2  0.08246674 -0.2576144  0.4225479 0.9240034`
`4-3 -0.56755212 -0.9017525 -0.2333518 0.0000861`


### How to check if we are in the Gaussian framework
Checking the assumptions on the noise
- independancy: by looking at the experimentation
- homoscedasticity (same variances)
- levene test: a Fisher test H0: all variances are equal H1: at least 2 are not
`summary(aov(abs(model$res)~vent))`
(here big p.value, so we conclude the variances are equal)
- bartlett test. (a test by likelihood ratio), assymptotically a Chi square random variable H0: equality of variances H1: variances are not equal
`bartlett.test(model$res~vent)`


- gaussianity with:
- shapiro test
`select.est<-Ozone[,"vent"]=='Est'`
`shapiro.test(Ozone[select.est, "maxO3"])`
> w observed value and associated p value, here if W is small we prefer it (but better to base decision on pvalue)
> H0: data are Gaussian  H1: not Gaussian
> Shapiro-Wilk test used to test the Gaussianity only, and is robust (better than Kolmogorov-Smirnov)
- checking the noise is Gaussian N(0, sigma square), is also checking the Y1 is Gaussian (N(mu1, sigma square)
here we are one 1 label, this explain why we can work directly on the response variable and no the residuals
if we work on the whole dataset, we are obliged to consider the residuals because the response
for all the individuals are not iid (not the same expectations)
we have to do this for each label, and for the whole set 
`qqnorm(Ozone[select.est, "maxO3"])`
- QQ plot, 
- kolmogorovv test, 










