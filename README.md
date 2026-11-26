# SWYNEX Biological Dataset Selection

**Submitted by:** Meghana S
**Institution:** JSS Academy of Higher Education & Research, Mysuru

## Selected Dataset
Gene expression signature of endometrial samples from women with and without endometriosis

| Detail | Information |
|---|---|
| Source | NCBI Gene Expression Omnibus (GEO) |
| Accession | GSE135485 |
| Link | https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE135485 |
| Organism | Homo sapiens |
| Technology | RNA-seq, Illumina HiSeq 3000 (GPL21290) |
| Total samples | 58 (54 endometriosis patients, 4 healthy controls) |

## Research Question
Which genes differ significantly between endometriosis samples and healthy endometrium, and can they point to candidate biomarkers?

## Objectives
1. Identify differentially expressed genes.
2. Compare upregulated and downregulated genes.
3. Understand molecular changes linked to endometriosis.
4. Identify candidate genes for further investigation.

## Why this dataset
- Purely computational (dry-lab) study, no wet-lab work needed.
- Public, well-annotated, with a clear patient vs. control comparison.

## Limitation
Only 4 healthy controls, so results are exploratory.

## Files
- `bioinformatics_projects.xlsx`: differential expression results with upregulated and downregulated gene sheets.

## Reference
NCBI GEO, accession GSE135485. 

Task 2: Gene Expression Analysis

Objective

To perform differential gene expression analysis using the selected NCBI GEO dataset GSE135485 and identify significantly upregulated and downregulated genes in endometriosis samples.

Dataset Information

- Dataset ID: GSE135485
- Source: NCBI Gene Expression Omnibus (GEO)
- Study: Gene expression in endometrial samples from women with and without endometriosis.
- Sample count: 58

Tools and Technologies

- Python
- Google Colab
- Pandas
- Matplotlib
- GitHub

Analysis Performed

1. Loaded and explored the gene expression dataset.
2. Performed differential gene expression analysis.
3. Identified significantly differentially expressed genes.
4. Filtered upregulated and downregulated genes using adjusted p-value and log2 fold-change criteria.
5. Generated a volcano plot to visualize gene expression changes.

Filtering Criteria

- Adjusted p-value (padj) < 0.05
- Upregulated genes: log2FoldChange > 1
- Downregulated genes: log2FoldChange < -1

Output Files

- "SWYNEX_Task2_GSE135485_Analysis.ipynb" – Python analysis notebook
- "GSE135485_Volcano_Plot.png" – Volcano plot visualization
- "GSE135485_significant_genes.csv" – Significant genes
- "GSE135485_upregulated_genes.csv" – Upregulated genes
- "GSE135485_downregulated_genes.csv" – Downregulated genes

Outcome

Completed gene expression data analysis and generated visual and tabular outputs to identify significant gene expression changes associated with endometriosis.
