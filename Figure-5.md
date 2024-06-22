## Survival analysis and Kaplan-Meier plots

Code used for the survival analyses and Kaplan-Meier plots may be provided upon request. 

## Copy number analysis and CNV landscape plots

Code used for the copy number analyses and CNV landscape plots may be provided upon request. 

## Evaluating the essentiality of genes of interest

To evaluate the essentiality of the genes of interest, we visualized the distribution of CRISPR dependency scores in subtype-specific BC cell lines from the DepMap portal. Additionally, to confirm the expression of the genes of interest in the same cell lines, we visualized their levels of expression as measured by RNA-seq (TPM). 

The Slurm and R scripts below were used to generate the dot plots of CRISPR dependency scores and RNA-seq expression box plots (shown in supplement):

* [scripts/DepMap_Analysis_Basal_Luminal-updates.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/main/scripts/DepMap_Analysis_Basal_Luminal-updates.sh)
* [scripts/DepMap_Analysis_Basal_Luminal-updates.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/main/scripts/DepMap_Analysis_Basal_Luminal-updates.R)
