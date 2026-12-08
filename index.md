index
================
Elena Montero Solis
2026-12-08

``` r
plot(cars$speed, cars$dist,
     xlab = "Velocidad", ylab = "Distancia de frenado",
     main = "Relación entre velocidad y distancia de frenadita")
```

<img src="index_files/figure-gfm/Grafica1-1.png" alt="" style="display: block; margin: auto;" />
**A mayor velocidad, mayor es la distancia de frenado lokito miooooo,
keep calm and be a cupcake de fresa**

``` r
plot(pressure)
```

![](index_files/figure-gfm/Grafica2-1.png)<!-- -->

## R Markdown

This is an R Markdown document. Markdown is a simple formatting syntax
for authoring HTML, PDF, and MS Word documents. For more details on
using R Markdown see <http://rmarkdown.rstudio.com>.

When you click the **Knit** button a document will be generated that
includes both content as well as the output of any embedded R code
chunks within the document. You can embed an R code chunk like this:

``` r
summary(cars)
```

    ##      speed           dist       
    ##  Min.   : 4.0   Min.   :  2.00  
    ##  1st Qu.:12.0   1st Qu.: 26.00  
    ##  Median :15.0   Median : 36.00  
    ##  Mean   :15.4   Mean   : 42.98  
    ##  3rd Qu.:19.0   3rd Qu.: 56.00  
    ##  Max.   :25.0   Max.   :120.00

## Including Plots

You can also embed plots, for example:

Note that the `echo = FALSE` parameter was added to the code chunk to
prevent printing of the R code that generated the plot.
