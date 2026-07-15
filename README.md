# Gastric Cancer RNA-seq Differential Expression Analysis

A differential expression analysis of TCGA-STAD (gastric adenocarcinoma) RNA-seq
data, comparing tumor and normal tissue samples to identify significant genes,
visualize expression patterns, test pathway-level biology, and evaluate a
machine learning classifier.

## Overview

This project analyzes RNA-seq data from 448 TCGA-STAD samples (412 tumor,
36 normal) to identify genes that differ between tumor and normal gastric
tissue, understand the biological processes involved, and test whether the
resulting gene signature can classify individual samples.

## Data

- **Source:** [GDC Data Portal](https://portal.gdc.cancer.gov/), TCGA-STAD project
- **Samples:** 412 tumor, 36 normal gastric tissue samples
- **Input:** Raw STAR gene counts (`augmented_star_gene_counts.tsv`), one file
  per sample, downloaded via the GDC Data Transfer Tool
- Raw count files and the full count matrix are not included in this repo due
  to size; see [Reproducing this analysis](#reproducing-this-analysis) below.

## Methods

1. Built a gene x sample count matrix from 448 raw GDC count files
2. Filtered low-count genes and removed summary rows
3. Ran differential expression analysis with [PyDESeq2](https://pydeseq2.readthedocs.io/)
   (design: `~condition`, contrast: Tumor vs Normal)
4. Filtered significant genes: `padj < 0.05` and `|log2FoldChange| > 1`
5. Visualized results with a volcano plot and a clustered heatmap of top DEGs
6. Ran pathway enrichment analysis (Enrichr, KEGG + GO Biological Process)
7. Trained and validated a Random Forest classifier on the top DEGs, including
   a data leakage check and fix

## Key Findings

**Differential expression:** 11,727 significant genes (8,043 upregulated in
tumor, 3,684 downregulated). Top genes included well-documented gastric cancer
markers such as COL10A1, COL11A1, CST1, ESM1, MMP11, and WNT2.

**Heatmap clustering:** the top 30 DEGs formed two clear gene groups — one
tied to extracellular matrix / collagen remodeling (COL10A1, COL11A1, MMP11),
and one tied to normal digestive/metabolic enzymes (ENPP7, ASAH2, TREH).
Clustering samples on these genes alone, with no label information given,
largely recovered the true tumor/normal groupings.

**Pathway enrichment:** downregulated genes showed strong, statistically
significant enrichment for normal digestive/metabolic pathways (drug
metabolism, fat digestion, bile secretion), with adjusted p-values as low as
2.3e-10 — directly confirming the metabolic gene cluster seen in the heatmap.
Upregulated genes showed a biologically coherent but statistically weaker
signal for extracellular matrix pathways.

**Machine learning classifier:** a Random Forest trained on the top 100 DEGs
achieved perfect classification (ROC-AUC = 1.0) on held-out test samples.
An initial version of this model showed data leakage (features were selected
using the full dataset, including test samples); this was identified and
corrected by re-running feature selection using only training data. The
corrected result was validated four independent ways (cross-validation, a
simpler Logistic Regression model, feature importance alignment with known
DEGs, and the biologically large fold-changes already observed) — full
details and reasoning are documented in the notebook.

**Overall:** tumor tissue in this dataset shows a coordinated loss of normal
digestive function alongside activation of tissue-remodeling genes, and this
signature is strong enough that a small gene panel reliably distinguishes
tumor from normal samples within this cohort.

## Figures

**Volcano Plot**
![Volcano Plot](volcano_plot.png)
All 57,297 genes plotted by fold change (x-axis) and statistical significance
(y-axis). Red = upregulated in tumor, blue = downregulated, gray = not
significant.

**Heatmap of Top 30 DEGs**
![Heatmap](degs_heatmap.png)
Hierarchical clustering of the top 30 differentially expressed genes across
all 448 samples. Rows are genes, columns are samples, colored by expression
relative to each gene's own average. The top strip shows true tumor (red) /
normal (blue) labels for comparison against the clustering.

**Pathway Enrichment — Upregulated Genes**
![Enrichment Up](enrichment_upregulated.png)
Top enriched pathways among upregulated genes, ranked by nominal p-value.
Dominated by extracellular matrix organization terms.

**Pathway Enrichment — Downregulated Genes**
![Enrichment Down](enrichment_downregulated.png)
Top enriched pathways among downregulated genes, ranked by nominal p-value.
Dominated by normal digestive/metabolic pathways, with strong statistical
significance surviving multiple-testing correction.

## Limitations

- This analysis compares tumor tissue to adjacent normal tissue within a
  single cohort (TCGA-STAD), which tends to show larger, more distinct
  expression differences than harder problems such as distinguishing cancer
  subtypes or predicting treatment response.
- The classifier has not been validated on an external, independent dataset,
  so its performance should not be assumed to generalize beyond this cohort.
- Pathway enrichment results for upregulated genes did not survive
  multiple-testing correction and should be treated as suggestive rather than
  statistically confirmed.

## Repository Structure

```
rna-seq-analysis/
├── rna_seq_analysis.ipynb      # Full analysis notebook
├── volcano_plot.png
├── degs_heatmap.png
├── enrichment_upregulated.png
├── enrichment_downregulated.png
├── requirements.txt
└── README.md
```

## Reproducing this analysis

1. Download the TCGA-STAD gene count files and sample sheet from the
   [GDC Data Portal](https://portal.gdc.cancer.gov/) using the GDC Data
   Transfer Tool
2. Create a virtual environment and install dependencies:
   ```
   pip install -r requirements.txt
   ```
3. Update the `project_dir` path near the top of the notebook to point to
   your local data folder
4. Run the notebook top to bottom

## Tools Used

Python, pandas, numpy, matplotlib, seaborn, PyDESeq2, gseapy, scikit-learn,
Jupyter