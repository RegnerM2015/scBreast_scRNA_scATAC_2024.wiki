## scRNA-seq processing 

To analyze the scRNA-seq cells from cell line samples, we merged the Seurat objects from all four cell line samples into one multi-sample Seurat object. This multi-sample scRNA-seq dataset was then re-processed (normalization, feature selection, PCA, etc.). 

* [scripts/CellLine_Samples_scRNA-Merge_And_ReCluster.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/CellLine_Samples_scRNA-Merge_And_ReCluster.sh)
* [scripts/CellLine_Samples_scRNA-Merge_And_ReCluster.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/CellLine_Samples_scRNA-Merge_And_ReCluster.R)

## scATAC-seq processing and integration with scRNA-seq

To analyze the Basal-like BC cells from Patients 5 and 6 as well as the luminal progenitor and basal epithelial cells from true normal Patients 1-4, we subsetted these cells from the multi-patient scATAC-seq dataset shown in main Figure 1. After subsetting, we performed dimensionality reduction to carry out the integration with its matching scRNA-seq dataset. More specifically, we again used Seurat's cross-modality integration approach to not only transfer cluster labels from scRNA to scATAC but to also infer gene expression profiles for each cell in scATAC-seq. After the integration procedure, we called peaks in the scATAC-seq data to identify possible regulatory elements located in regions of accessible chromatin. The Slurm and R scripts below were used to perform subsetting, dimensionality reduction, integration with scRNA-seq, and peak calling:

* [scripts/Basal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Basal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.sh)
* [scripts/Basal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Basal_And_TN_Samples_scATAC-Subset_DimReduc-TESTING3.R)
* [scripts/Basal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Basal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.sh)
* [scripts/Basal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Basal_And_TN_Samples_scATAC-Transfer_Labels_from_scRNA_Call_Peaks-TESTING3.R)

## Peak-to-gene association analysis in Basal-like and Luminal cell lines 
In progress
## Figure 5 plotting
In progress
