An install file is provided (INSTALL.R). The user can copy and paste the following line on a R shell.

```r
install.packages(c("shiny",
                   "shinydashboard",
                   "klaR",
                   "formattable",
                   "bcp",
                   "plyr",
                   "kableExtra",
                   "randomForest",
                   "heatmaply"),depencies=T)

if (!requireNamespace("BiocManager", quietly = TRUE))
  install.packages("BiocManager")

BiocManager::install("ChIPpeakAnno")
BiocManager::install("ComplexHeatmap")
```