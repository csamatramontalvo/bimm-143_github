# class 07: Machine Learning 1
Calista Samatra-Montalvo

## Background

Today, we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionality reduction**.

## K-means

The main function in “base R” from K-means clustering is called
`k-means()`

Before we go too deep, let’s make some “simple” data that we can cluster
and know if we are getting good results or not. To do this we can use
the `rnorm()` function:

``` r
#tells us how many things we wanna get back AKA output
rnorm(10)
```

     [1]  0.833141485  0.741781393 -0.009104108 -0.962853668 -2.024155494
     [6]  0.078402888  0.408890533 -0.717027236  0.082660098  2.677493162

``` r
hist(rnorm(100000))
```

![](class07_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at +3 and a second set with a mean of +3

``` r
tmp <- c(rnorm(30,mean=-3), rnorm(30,mean=+3))
x <- cbind(tmp, rev(tmp))
x
```

                 tmp           
     [1,] -4.3556858  3.1898499
     [2,] -3.3314171  2.8302136
     [3,] -2.8434441  3.2680013
     [4,] -3.6554785  4.5776029
     [5,] -2.2478986  3.4621750
     [6,] -3.6117418  1.3281187
     [7,] -2.1689384  3.4494687
     [8,] -1.8651765  3.5867204
     [9,] -1.7930441  3.5880040
    [10,] -2.7327273  3.1768781
    [11,] -0.4442348  4.3192573
    [12,] -3.2501625  4.2938540
    [13,] -0.9669757  4.3430561
    [14,] -3.2759359  2.8356128
    [15,] -2.8526731  1.3456976
    [16,] -4.2714843  3.6797227
    [17,] -1.4251964  3.2454628
    [18,] -4.3764897  0.6635909
    [19,] -2.0143050  4.2000834
    [20,] -3.4442037  2.3850581
    [21,] -2.3087302  2.9348590
    [22,] -3.0289781  3.1765655
    [23,] -3.0284204  0.7122956
    [24,] -0.6383412  3.6178609
    [25,] -2.7910657  2.5603170
    [26,] -5.1705716  3.2305324
    [27,] -2.5360618  4.5434081
    [28,] -1.8337793  5.4765976
    [29,] -3.1562254  2.2270267
    [30,] -3.9004892  5.1885999
    [31,]  5.1885999 -3.9004892
    [32,]  2.2270267 -3.1562254
    [33,]  5.4765976 -1.8337793
    [34,]  4.5434081 -2.5360618
    [35,]  3.2305324 -5.1705716
    [36,]  2.5603170 -2.7910657
    [37,]  3.6178609 -0.6383412
    [38,]  0.7122956 -3.0284204
    [39,]  3.1765655 -3.0289781
    [40,]  2.9348590 -2.3087302
    [41,]  2.3850581 -3.4442037
    [42,]  4.2000834 -2.0143050
    [43,]  0.6635909 -4.3764897
    [44,]  3.2454628 -1.4251964
    [45,]  3.6797227 -4.2714843
    [46,]  1.3456976 -2.8526731
    [47,]  2.8356128 -3.2759359
    [48,]  4.3430561 -0.9669757
    [49,]  4.2938540 -3.2501625
    [50,]  4.3192573 -0.4442348
    [51,]  3.1768781 -2.7327273
    [52,]  3.5880040 -1.7930441
    [53,]  3.5867204 -1.8651765
    [54,]  3.4494687 -2.1689384
    [55,]  1.3281187 -3.6117418
    [56,]  3.4621750 -2.2478986
    [57,]  4.5776029 -3.6554785
    [58,]  3.2680013 -2.8434441
    [59,]  2.8302136 -3.3314171
    [60,]  3.1898499 -4.3556858

``` r
plot(x)
```

![](class07_files/figure-commonmark/unnamed-chunk-3-1.png)

Now Try `kmeans()` on this input data `x`

``` r
# componenets tell you how to get results of this cluster
k <- kmeans(x, centers =2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
            tmp          
    1  3.247883 -2.777329
    2 -2.777329  3.247883

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 76.86543 76.86543
     (between_SS / total_SS =  87.6 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use `k$size` etc. to access each component
result: \> Q. How many points are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

            tmp          
    1  3.247883 -2.777329
    2 -2.777329  3.247883

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers?

``` r
plot(x,col=c(1,2))
```

![](class07_files/figure-commonmark/unnamed-chunk-8-1.png)

``` r
plot(x, col=k$cluster)
points(k$centers,col="blue",pch=15)
```

![](class07_files/figure-commonmark/unnamed-chunk-9-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure with points colored by cluster and showing the cluster centers?

``` r
k4 <- kmeans(x, centers=4)
k4
```

    K-means clustering with 4 clusters of sizes 13, 13, 17, 17

    Cluster means:
            tmp          
    1 -3.591915  2.320354
    2  2.320354 -3.591915
    3 -2.154411  3.957170
    4  3.957170 -2.154411

    Clustering vector:
     [1] 1 1 3 3 3 1 3 3 3 3 3 3 3 1 1 1 3 1 3 1 3 1 1 3 1 1 3 3 1 3 4 2 4 4 2 2 4 2
    [39] 2 4 2 4 2 4 2 2 2 4 4 4 4 4 4 4 2 4 4 4 2 2

    Within cluster sum of squares by cluster:
    [1] 18.38143 18.38143 23.52486 23.52486
     (between_SS / total_SS =  93.3 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

``` r
k4$cluster
```

     [1] 1 1 3 3 3 1 3 3 3 3 3 3 3 1 1 1 3 1 3 1 3 1 1 3 1 1 3 3 1 3 4 2 4 4 2 2 4 2
    [39] 2 4 2 4 2 4 2 2 2 4 4 4 4 4 4 4 2 4 4 4 2 2

``` r
k4$centers
```

            tmp          
    1 -3.591915  2.320354
    2  2.320354 -3.591915
    3 -2.154411  3.957170
    4  3.957170 -2.154411

``` r
plot(x, col=k4$cluster)
points(k$centers, col="blue", pch=15)
```

![](class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> \***N.B** You need to tell k-means the number of clusters (i.e. selt
> `centers=2`)!

One approach is to try different values for `centers` and then pick the
best one:

``` r
ans <- NULL
for(i in 1:10) {
  cat(i, "\n")
  km <- kmeans(x, centers=i)
  ans <- c(ans,km$tot.withinss)
}
```

    1 
    2 
    3 
    4 
    5 
    6 
    7 
    8 
    9 
    10 

``` r
plot(ans, type="o",
     xlab="Number of Clusters",
     ylab="Total Sum of Square Distance")
```

![](class07_files/figure-commonmark/unnamed-chunk-12-1.png)

## Principle Component Analysis (PCA)

PCA is a dimensionality reduction method that is popular for revealing
patterns in complex data sets.

### Analysis of UK Food Data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

## Data Import

This data is made available in CSV format so we can use `read.csv()`:

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
x
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> Q1. How many rows and columns are in your new data frame names x? What
> R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

> Q2. Which approach to solving the ‘row-names problem’ mentioned above
> do you prefer and why? Is one approach more robust than another under
> certain circumstances?

``` r
barplot(as.matrix(x), beside = T, col = rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q3. Changing what optional argument in the above barplot() function
> results in the following plot?:

``` r
barplot(as.matrix(x), beside=F, col=rainbow(nrow(x)))
```

![](class07_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
# changing T to F
```

> Q4. Changing what optional argument in above ggplot() code results in
> a stacked barplot figure?: HW

## Pairs plots and heatmaps

One plot that can be useful for relatively small datasets is a `pairs()`
plot.

> Q5. We can use the pairs() function to generate all pairwise plots for
> our countries. Can you make sense of the folliwng code and resulting
> figure? What does it mean if a given point lies on the diagonal for a
> given plot?

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](class07_files/figure-commonmark/unnamed-chunk-17-1.png)

> **Key Point**: Even relatively small datasets can prove challenging to
> interpret

Given that it is quite difficult to make sense of even this relatively
small data set. Hopefully, we can clearly see that a powerful analytical
method is absolutely necessary if we wish to observe trends and patterns
in larger datasets.

## PCA to the rescue!

The main function in “base” R for PCA is called `prcomp()`: This
function will require the transpose of our dataset

``` r
pca <- prcomp (t(x))
```

We can see how well our PCA results are doing in terms of the *variance
captured* form the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my `pca` result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these `pca$x` is our main result. We can use it to make a results
figure often called a PCA plot (or score plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

``` r
library(ggplot2)

ggplot(pca$x) + aes(PC1, PC2) + geom_point(col=c("orange","red","blue","darkgreen"))
```

![](class07_files/figure-commonmark/unnamed-chunk-22-1.png)

A “loadings” plot can show us how the original dimensions/variables
contribute to our new PC axis. This is detailed in the `pca$rotation`
component of our result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation)+ 
  aes(PC1,row.names(pca$rotation))+ 
  geom_col()
```

![](class07_files/figure-commonmark/unnamed-chunk-24-1.png)
