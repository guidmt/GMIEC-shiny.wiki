**To run GMIEC-shine use the follow procedures:**

1. Download GMIEC-shiny from the repository
2. Copy and paste the following lines:

```r
library(shiny)
library(ComplexHeatmap)

setwd("/directory/GMIEC_shiny2-master")

options(shiny.fullstacktrace=TRUE)

shinyAppDir(appDir="/directory/GMIEC_shiny2-master")
```

NOTE: /directory/GMIEC_shiny2 it is the directory in which the user download GMIEC-shiny2

The option shiny.fulstacktrace = TRUE it is important to run shiny and handle big datasets.