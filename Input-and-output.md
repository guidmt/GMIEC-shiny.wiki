## INPUT FILE:

**omics data**: gene-expression, copy-number, epigenetics and mutations data in the form of tab-delimited files. In the case the genetic variants data, the user might create a file with only the mutations of interest (e.g. with deleterious variants).  **A maximum number of two datasets are required to run one analysis with GMIEC.**

Note: GMIEC convert transform the **gene-expression** data in log 2 scale and scale the gene-expression values for each gene computing a z-score. Upload normalized or raw values not in log scale. **Copy number variation** data can be provided as continuous or discrete values with a range of negative and positive values and zero values that described neutral or loh copy number values. Negative values are regions of copy number depleted, positive values are segments with gain or amplifications in their copy-number. **Methylation data**, upload a matrix with values from 0 to positive (hypermethylated regions).

**drugs-genes table**: a tab delimited file with the association between genes and drugs. The user can create a custom file selecting only the drugs and genes that are important for the disease of interest.**This file is mandatory.**

**clinical data**: a tab delimited file with clinical variables to include in the analysis. **This file is mandatory.** When this file is not available, the user can create one in which the first column contains the id of samples and the other columns contains “false” variables in which the cells containing a string (e.g. not available).

| sample_id     | false_clinical_variable|
| ------------- | ------------- |
| ID1 | "not_available" |
| ID2 | "not_available" |

**Note: when you create or parse your clinical data file, avoid the usage of column names with the symbol "_". This does not create conflict to GMIEC, but can generate errors in GMIEC-VIS.**

**list of genes**: a list of genes of interest (e.g. genes of a pathway). The list of genes can be directly uploaded by the user. Otherwise if the user provides a file with genomic coordinates, the list of genes is obtained through an annotation step.  

**Optional input files**
GMIEC, can be run with different options, other files of input can be provided by the user:
**bed file**: the user can upload a bed file, tab-delimited, with three columns: chromosome, start, end. 
**annotation file**: tab-delimited annotation file, important when the user upload a bed file, this can be retrieved from refseq, gencode, ensembl etc.

****NOTE: ** It is important that the name of the samples between the different dataset are the same (not the number of samples).**

## OUTPUT FILE:
The output of GMIEC is a tab delimited file and can be easily open with Microsoft Excel or Libre/Open Office. This output contains the gene modules (gene groups or GMs) and drug modules (drug groups or DMs) identified during the analysis. The output reports also columns containing the scores, that are a quantification of the level of genomic alterations of the genes in GM, and the fraction of drugs linked to  specific GMs. 