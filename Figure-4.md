## scRNA-seq processing 

To analyze the Luminal BC cells from Patients 7-15 as well as the mature luminal cells from true normal Patients 1-4, we subsetted these cells from the multi-patient scRNA-seq dataset shown in main Figure 1. The resulting subset was re-processed (normalization, feature selection, dimensionality reduction, etc.) and clustered, as performed in the Basal-like subtype analysis. The Slurm and R scripts below were used to perform this subsetting operation followed by re-processing and clustering: 

* [scripts/Luminal_And_TN_Samples_scRNA-Subset_And_ReCluster-TESTING.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Luminal_And_TN_Samples_scRNA-Subset_And_ReCluster-TESTING.sh)
* [scripts/Luminal_And_TN_Samples_scRNA-Subset_And_ReCluster-TESTING.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Luminal_And_TN_Samples_scRNA-Subset_And_ReCluster-TESTING.R#L4)

## scATAC-seq processing and integration with scRNA-seq

To analyze the Luminal BC cells from Patients 7-15 as well as the mature luminal cells from true normal Patients 1-4, we subsetted these cells from the multi-patient scATAC-seq dataset shown in main Figure 1. After subsetting, we performed dimensionality reduction to carry out the integration with its matching scRNA-seq dataset, as performed in the Basal-like subtype analysis. After the integration procedure, we called peaks in the scATAC-seq data as performed in the Basal-like subtype analysis. The Slurm and R scripts below were used to perform subsetting, dimensionality reduction, integration with scRNA-seq, and peak calling:

* [scripts/Luminal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.s](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Luminal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.sh)
* [scripts/Luminal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Luminal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.R)
* [scripts/Luminal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Luminal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.sh)
* [scripts/Luminal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Luminal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.R)

## Differential peak-to-gene association analysis 

As performed in the Basal-like subtype analysis, we carried out the differential peak-to-gene association analysis between Luminal BC and normal mature luminal cells. The Slurm and R scripts below were used to generate the metacells for each patient and perform both phases of the differential peak-to-gene association analysis:

* [scripts/scLME_update-metacells-Luminal-SingFits_OLS.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/scLME_update-metacells-Luminal-SingFits_OLS.sh)
* [scripts/scLME_update-metacells-Luminal-SingFits_OLS.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/scLME_update-metacells-Luminal-SingFits_OLS.R)

## Differential gene expression, differential peak accessibility, and Figure 4 plotting

Differential gene expression and peak accessibility testing were carried out on a pseudo-bulk scale (to overcome pseudoreplication bias) using the DESeq2 R package, as performed in the Basal-like subtype analysis. 

To visualize the scRNA-seq and scATAC-seq cells in the Luminal subtype analysis, we plotted the UMAP plots for each, as performed in the Basal-like subtype analysis. We visualized the results from the first phase of the differential peak-to-gene association analysis with proportion bar charts (shown in Supplement), as performed in the Basal-like subtype analysis. To visualize the results from the second phase of the differential peak-to-gene association analysis, we plotted the scatter plots of effect sizes for the significant differential peak-to-gene associations (shown in Supplement), as performed in the Basal-like subtype analysis. 

The Slurm and R scripts below were used to perform the differential gene expression and peak accessibility testing as well as generate the UMAP plots, proportion bar charts, and scatter plots:

* [scripts/Basal_Cohort_Results.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Basal_Cohort_Results.sh)
* [scripts/Basal_Cohort_Results.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Basal_Cohort_Results.R)
