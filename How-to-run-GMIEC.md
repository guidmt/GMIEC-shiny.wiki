**To run GMIEC-shine use the follow procedures:**

1. Download GMIEC-shine from the repository
2. Copy and paste the following lines:

```r
library(shiny)
setwd("/directory/GMIE_shiny2")

options(shiny.fullstacktrace=TRUE)

shinyAppDir(appDir="/directory/GMIE_shiny2")
```

NOTE: /directory/GMIEC-shiny2 it is the directory in which the user download GMIEC-shiny

The option shiny.fulstacktrace = TRUE it is important to run shiny and handle big datasets.