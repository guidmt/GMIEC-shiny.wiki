**GMIEC-results**

GMIEC-results is the sub-application of GMIEC that allows to simply the output of GMIEC and select automatically a module from each patient of a dataset. This section it is organized in two tabs:'**Parse GMIEC results**' and '**Heatmap module for patient**'.

**Parse GMIEC results** 
This application support the user to simply the output of GMIEC and select the module using different criteria:
With this application the user can:

1. Select only the active modules from the patients
2. Select only the inactive modules from the patients
3. Select only the active modules associated with drugs
4. Select only the inactive modules associated with drugs

To run an analysis with GMIEC-results:

1. Upload a table generated with GMIEC
2. Select the algorithm used to generate the data
3. Select which modules do you want select
4. Click on 'Create report!' to obtain the a simplified version of the output GMIEC and modules selected.

The output is a tab-delimited files with the following columns: i) sample ID, ii) scores iii) genes in module, iv) drugs in module. 
**Warning!** The file must contain an header with the following strings for column: patientID, score, genes_in_module, drugs_in_module.

**Heatmap module for patient** 

This application receive as input the tab-delimited file created with 'Parse GMIEC-results'. With this application the user can explore the levels of gene-expression, copy-number variation, methylation of the modules. 
The user can create a custom file using the modules identify with a different approach from those implemented in 'Parse GMIEC-results'. To create this file are mandatory the following columns: i) sample ID, ii) scores iii) genes in module, iv) drugs in module. The name of the columns must be: patientID, score, genes_in_module, drugs_in_module.

How to run this application:
1. Upload a table generated with 'Parse GMIEC-results' or a similar table created by the user
2. Upload gene-expression data
3. Upload copy-number variation data
4. Upload methylation data
5. Upload mutation data
6. Click on 'Create report!'

**Note:** When the user wants upload only two omics data set (e.g. gene-expression and copy number variation), first click on 'Analysis using two datasets'. Then, select the type of dataset uploaded.

The user can download an html report clicking on 'Download report html'.