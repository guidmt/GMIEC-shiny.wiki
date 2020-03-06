### **GMIEC**

GMIEC is a shiny application to integrate multi-omics data. 
GMIEC is a new user-friendly and flexible application that allows to integrate gene-expression, copy-number variation,
methylation, Chromatin Immuno-Precipitation followed by sequencing (ChIP-seq) data, and mutations at the level of single patient. More interestingly, GMIEC facilitates the identification of groups of genes, that presents genomic alterations (e.g. copy number alterations).This can be a support help the researchers, to identify the de-regulated genes in a given disease, but also to identify discover novel pharmacological target molecules.

**_GMIEC allows to:_**
1. Characterize the molecular alterations (e.g. copy number alterations) in a set of given genes at the level of single patients. These data are integrated with a file that contains the association between genes and drugs.
2. Through the computation of a S-score GMIEC:
* identify groups of genes that are **over-activated**. The genes that are over-activated and not links with known drugs, can ben considered such points of susceptibility and novel putative targets for therapies. Moreover, given that the analysis it is performed at the level of single patient, the user can use the output of GMIEC to explore the molecular differences between the patients and identify therapies specifics for each patient. Because GMIEC annotate the genes with the drugs, the user can for example identify genes (and linked drugs) that are over-activated in one patient, whereas in other patient, the same genes can be suppressed, thus with a low therapeutic interest. 
*  identify groups of genes that are **suppressed**. These genes can explain mechanisms biological mechanisms and onset of drug resistance. 

**Prerequisite**
* Install R >= 3.5.0, available on https://cran.r-project.org/
* for windows user install RStudio (Optional), available on https://www.rstudio.com/products/rstudio/download/
* dependencies R packages: shiny, stats,shinydashboard, rmarkdown, klaR, plyr, ChIPpeakAnno, stats, bcp, heatmaply, formattable, kableExtra, ggplot2, pysch, factoextra, randomForest.
* To install all these packages, use the installation file provided on https://github.com/guidmt/GMIEC-shiny 

A complete manual it is available, click on 'Download' to get the file:

https://github.com/guidmt/GMIEC-shiny/blob/master/GMIEC_user_manual.docx

**The features of GMIEC make it a tool that could be useful in the context of the data integration, data mining and data-exploration at the level of single patient. GMIEC is a tool that is provided only to perform analysis, exploratory analysis in basic and bioinformatic research with a scientific usage. GMIEC was not develop as tool to use in the clinical practice and authors decline each responsibility on its usage.**