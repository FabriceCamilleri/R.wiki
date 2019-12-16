# Analysis of variance

Y=XB+U

### Creation of the X
`X=matrix(data=c(rep(1,500), c(rep(1,110), rep(0,390)), c(rep(0,110), rep(1,130), rep(0,260)), c(rep(0,240), rep(1,140), rep(0, 120)), c(rep(0,380), rep(1, 120))), ncol=5)`

### Creation of B
`B=matrix(data=c(5, 1.2, 0.8, 1.25, 0.75), ncol=1)`

### Creation of Y
Y=X%x%B+rnorm(500)

Creation of the factor vector
F=factor(c(rep(1,110), rep(2, 130), rep(3, 140), rep(4, 120)))

### Visualization of the boxplots
boxplot(Y~F)

### Variance analysis
VA=lm(Y~F)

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


### Fisher text (ANOVA)
anova(VA)

`Analysis of Variance Table`

`Response: Y`
           `Df Sum Sq Mean Sq F value    Pr(>F)    `
`F           3  44.17 14.7248  13.558 1.629e-08 ***`
`Residuals 496 538.70  1.0861                      `
`---`
`Signif. codes:  0 ‘***’ 0.001 ‘**’ 0.01 ‘*’ 0.05 ‘.’ 0.1 ‘ ’ 1`





