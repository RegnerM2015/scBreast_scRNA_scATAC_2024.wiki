## Survival analysis and Kaplan-Meier plots

Code used for the survival analyses and Kaplan-Meier plots may be provided upon request. 

## Copy number analysis and CNV landscape plots

Code used for the copy number analyses and CNV landscape plots may be provided upon request. 

## Analysis of CRISPR dependency scores

To evaluate the essentiality of the genes of interest, we visualized the distribution of CRISPR dependency scores in subtype-specific BC cell lines from the DepMap portal. Additionally, to confirm the expression of the genes of interest in the same cell lines, we visualized their levels of expression as measured by RNA-seq (TPM). 

The Slurm and R scripts below were used to generate the dot plots of CRISPR dependency scores and RNA-seq expression box plots (shown in supplement):

* [scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.sh)
* [scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.R)






## scATAC-seq processing and integration with scRNA-seq

To analyze the scATAC-seq cells from all cell line samples (HCC1143, SUM149PT, MCF7, and T47D), we screened for scATAC-seq cells derived from cell line samples (excluding patient samples). We then carried out dimensionality reduction and gene scoring before transferring cell line identity labels and gene expression profiles from the multi-sample scRNA-seq dataset using Seurat's CCA-based cross-modality integration approach. Note that we leveraged the ground truth identities of scATAC-seq cells to assess the performance of the integration procedure by calculating the percentage of scATAC-seq cells correctly assigned to their true cell line identity. After the integration procedure, we called peaks in the scATAC-seq data to identify possible regulatory elements located in regions of accessible chromatin. 

The Slurm and R scripts below were used to screen for scATAC-seq cell line cells, followed by dimensionality reduction, gene scoring, integration with scRNA-seq, and peak calling:

* [scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.sh)
* [scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/CellLine_Samples_scATAC-Subset_GeneScoring_DimReduc_TransferLabels_CallPeaks.R)

## Peak-to-gene association analysis in Basal-like and Luminal subtype cell lines 

Similar to the first phase of the differential peak-to-gene association analysis performed in the Basal-like and Luminal subtype _patient_ analyses, we performed independent peak-to-gene association analyses in the Basal-like subtype (HCC1143, SUM149PT) and Luminal subtype cell lines (MCF7, T47D). Again, we constructed metacells for each cell line sample, and within each condition (Basal-like/Luminal), we fitted the following linear mixed-effects model for every peak located within 500 kb of each gene:

  `gene expression ~ peak accessibility + (1|cell line)`

The Slurm and R scripts below were used to generate the metacells for each cell line sample and perform the peak-to-gene association analysis within each condition (Basal-like/Luminal):

* [scripts/scLME_update-metacells-SingFits_OLS-CellLines.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/scLME_update-metacells-SingFits_OLS-CellLines.sh)
* [scripts/scLME_update-metacells-SingFits_OLS-CellLines.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/scLME_update-metacells-SingFits_OLS-CellLines.R)

## Figure 5 plotting

To visualize the scRNA-seq and scATAC-seq cells in the cell line analysis, we plotted the UMAP plots for each, color-coded by cell line (as performed in the Basal-like and Luminal subtype _patient_ analyses). 

We visualized the results from the peak-to-gene association analysis by generating proportion bar charts showing the genomic distribution and ENCODE annotation status for Basal-specific, Luminal-specific, and shared peak-to-gene associations (as performed in the Basal-like and Luminal subtype _patient_ analyses).

Next, we performed a comparative analysis of the peak-to-gene associations identified in the patient analyses (_in vivo_) with the peak-to-gene associations identified in the cell line analysis (_in vitro_). More specifically, we identified putative enhancer-target gene pairs in each setting by screening for significant peak-to-gene associations with effect sizes greater than zero. We performed this analysis by subtype (Basal-like BC _in vitro_ v. _in vivo_ and Luminal BC _in vitro_ v. _in vivo_) and visualized the overlaps of unique enhancer-regulated genes between _in vitro_ and _in vivo_ subtype-specific BC cells in the form of Venn diagrams. 

Similar to the Basal-like and Luminal subtype patient analyses, we performed a gene set over-representation/enrichment analysis of the shared enhancer-regulated genes between _in vitro_ and _in vivo_ subtype-specific BC cells. 

We also investigated the distributions of linked genes per enhancer, and vice versa, for _in vitro_ and _in vivo_ subtype-specific BC cells.  We visualized these distributions in histograms and proportion bar charts showing the proportions of enhancers linked to three or more genes and the proportions of genes linked to three or more enhancers for _in vitro_ and _in vivo_ subtype-specific BC cells. 

The Slurm and R scripts below were used to generate all of the visualizations described above: 

* [scripts/Cell_Line_Cohort_Results.sh](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Cell_Line_Cohort_Results.sh)
* [scripts/Cell_Line_Cohort_Results.R](https://github.com/RegnerM2015/scBreast_scRNA_scATAC_2024/blob/a5b56687f8ff5c2bde23fde42839ee367887d2b6/scripts/Cell_Line_Cohort_Results.R)
