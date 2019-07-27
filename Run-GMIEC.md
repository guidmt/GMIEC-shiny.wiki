**Analysis of 4 omics dataset**

1. run the application
2. Click on GMIEC. 
3. Upload the gene-expression, copy-number variation, methylation, mutation data. 
4. Upload clinical data **(mandatory)**
5. Upload the file with the association drugs-genes **(mandatory)**

**GMIEC options**
1. **using the genes identified with the annotation step**: This option is useful when the user want use a list of genes obtained from the annotation of a bed file. In this case the user must upload other two files 1) the annotation file 2) a bed file
2. **using all genes**: this option is only available when you want run an analysis with GMIEC with only two datasets.
3. **a list of genes**: the standard way to run GMIEC, the user can upload a list of genes.  

**Type of analysis with GMIEC**

GMIC can receive 2 or 4 omics dataset (default). For the analysis of only 2 dataset click on **'Analysis only two datasets'** and check the type of datasets (2) that will be upload (e.g. gene-expression, methylation data). 

**Type of algorithms**

1. **random forest + k-means**: **the most important and useful option implemented in GMIEC**. Use this option if you want identify active and suppressed groups of genes. GMIEC will computed other scores important 1) to identify the fraction of drugs that are links with a given set of genes in one module (rgd scores) 2) to combine the S-score and the rgd scores.  This options allows: 1) to upload 2 or 4 datasets 2) use the options 1 and 3 described in the previously section.

2. **logic rules + k-mode**: this option does not allow the computation of a s-score, but a score (sad score) that combine the fraction of drugs identified with the levels of genetic alterations identify in a group of genes. The user can use the output of this analysis to identify groups of genes that are alterated (e.g. copy-number) in a given set of genes. 

**Number of clusters (k):**
Define the number of clusters to use for the segmentation of the data after random forest and the logic rules.  The number of clusters depends on the type of data and the length of genes upload (or identify after annotation). For short gene-list (e.g. <50) use a low number of clusters (e.g. 5). Otherwise run GMIEC with more clusters (e.g. 15).

**After that the files are upload, and the options defined, click on run analysis. Wait for the window that highlight the end of the analysis. Click on download to get the results of GMIEC.**