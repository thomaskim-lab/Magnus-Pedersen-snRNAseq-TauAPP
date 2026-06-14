# Magnus-Pedersen-snRNAseq-TauAPP

Single-nucleus RNA sequencing (snRNA-seq) of the cortex and hypothalamus from
6 month-old wild-type (WT) and TauAPP mice, a model of Alzheimer's disease. This
repository contains the R/Seurat analysis workflow used in my bachelor thesis,
comparing neuronal population representation, gene expression, and pathway
activity between genotypes and across neuronal populations within each region.

## Project

The two brain regions are analysed in parallel with the same workflow logic.
Each region has one WT and one TauAPP sample, which are merged and analysed
together. The pipeline runs from raw Parse Biosciences digital gene expression
(DGE) matrices through quality control, clustering, neuronal subclustering,
composition analysis, differential gene expression (DEG), and pathway activity
scoring.

**Important caveat:** there is one biological sample per genotype, so genotype
and sample are confounded. Genotype comparisons (DEG and pathway activity) are
therefore descriptive and hypothesis-generating, not replicate-level statistical
evidence.

## Repository structure

The two regions live in separate folders. Within each, scripts are numbered
01–06 and are intended to be run in order.

```
Cortex/
  01_Cortex_Preprocessing_QC_Merge.Rmd
  02_Cortex_Broad_Clustering_Cleanup.Rmd
  03_Cortex_Neuron_Subclustering.Rmd
  04_Cortex_Sample_Distribution.Rmd
  05_Cortex_Gene_Regulation.Rmd
  06_Cortex_DEG_Pathway_Interpretation.Rmd
Hypothalamus/
  01_Hypothalamus_Preprocessing_QC_Merge.Rmd
  02_Hypothalamus_Broad_Clustering_Cleanup.Rmd
  03_Hypothalamus_Neuron_Subclustering.Rmd
  04_Hypothalamus_Sample_Distribution.Rmd
  05_Hypothalamus_Gene_Regulation.Rmd
  06_Hypothalamus_DEG_Pathway_Interpretation.Rmd
```

## What each step does

- **01 – Preprocessing, QC and merge:** load the WT and TauAPP DGE matrices,
  apply quality-control filtering, and merge the two samples into a single
  Seurat object (SCT normalisation).
- **02 – Broad clustering and cleanup:** cluster all nuclei, annotate broad cell
  classes, and retain the neuronal population for downstream analysis.
- **03 – Neuron subclustering:** subcluster the neuronal nuclei and annotate
  neuronal populations (cortex: layer/subtype markers; hypothalamus:
  neuropeptide/nucleus markers).
- **04 – Sample distribution:** compare neuronal population composition between
  genotypes (log2 composition ratios with a pseudocount; percentage-based
  composition categories).
- **05 – Gene regulation:** differential gene expression between genotypes. The
  comparison is TauAPP vs WT (ident.1 = TauAPP, ident.2 = WT), so a positive
  avg_log2FC means higher in TauAPP and a negative value means higher in WT.
- **06 – DEG pathway interpretation:** Reactome enrichment on the DEG set, plus
  independent AUCell pathway activity scoring using local Module E/R/S/T Reactome
  gene sets (filtered to pathways with ≥10 genes present in the object, SCT data,
  WT-derived 90th-percentile thresholds; frac_diff = fraction high-scoring in
  TauAPP − fraction high-scoring in WT). Pathway results are exploratory
  cell-level comparisons.

## How to run

Run within each region folder in numerical order, 01 → 06. Each script defines
its own output directory structure and creates it automatically (`dir.create`),
and includes checks for required input files, folders, metadata columns, and
genes.

## Output structure (not included in this repository)

Per lab policy, only code is uploaded; output files (RDS objects, tables, plots)
are not. For reference, each region's scripts write to a per-step output tree,
for example:

```
05_gene_regulation/{DEG_tables, plots, RDS_objects}
06_DEG_pathway_interpretation/{00_input, tables, plots, aucell_pathway_scoring}
```

## Session info

Analysis was run in R 4.3.3 (Windows) with Seurat 5.2.1 / SeuratObject 5.2.0.
Key packages include glmGamPoi and harmony (SCT normalisation and integration),
clusterProfiler and ReactomePA (Reactome enrichment), AUCell (pathway activity
scoring), and ComplexHeatmap (heatmaps). The full R version and package list is
recorded in `sessionInfo.txt`.

## Notes

Input data are not included. The scripts expect Parse Biosciences DGE output as
input; data paths are defined near the top of each 01 script and should be
adjusted to your local data location.
