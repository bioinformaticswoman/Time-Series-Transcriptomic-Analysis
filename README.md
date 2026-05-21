# Time-Series-Transcriptomic-Analysis
Time-Series Transcriptomic Analysis of Circadian Gene Regulation in Synechocystis sp. PCC 6803

**Description:** Time-series RNA-seq analysis of rhythmic gene regulation in cyanobacteria.

## Overview

This project analyzes time-series transcriptomic data from *Synechocystis* sp. PCC 6803 to investigate rhythmic and temporally regulated gene expression under light-dark/circadian conditions.

The workflow uses a public GEO RNA-seq dataset and applies a reproducible computational biology pipeline including preprocessing, quality control, exploratory analysis, differential expression, rhythmicity modeling, co-expression analysis, and pathway-level interpretation.

The project is designed as a beginner-friendly but research-oriented bioinformatics portfolio project suitable for students interested in computational systems biology, transcriptomics, circadian biology, and cyanobacterial gene regulation.

## Project Title

**Circadian RNA-seq in Synechocystis**

## Short Description

Time-series RNA-seq analysis of rhythmic gene regulation in cyanobacteria.

## Research Question

Which genes and biological pathways show rhythmic or temporally regulated expression patterns across light-dark/circadian conditions in *Synechocystis* sp. PCC 6803?

## Dataset

- **Source:** Gene Expression Omnibus (GEO)
- **Accession:** GSE132275
- **Organism:** *Synechocystis* sp. PCC 6803 context
- **Data type:** RNA-seq processed count matrix
- **Samples:** 24
- **Conditions:** Wild type and `kaiAB1C1` deletion mutant
- **Time points:** ZT0.5, ZT5.5, ZT11.5, ZT12.5, ZT17.5, ZT23.5
- **Replicates:** 2 biological replicates per condition/time point

Processed normalized counts were used to keep the workflow reproducible and executable in Google Colab without requiring raw FASTQ alignment.

## Methods

The notebook performs the following analyses:

1. **Environment setup**
   - Installs and imports required Python libraries
   - Creates organized output folders
   - Sets reproducibility seeds

2. **Data acquisition**
   - Downloads processed GEO count data
   - Loads expression and annotation tables
   - Parses sample metadata from GEO sample names

3. **Preprocessing**
   - Removes missing values
   - Filters low-expression genes
   - Applies log2 transformation
   - Computes gene-wise z-scores for heatmaps

4. **Quality control and exploratory analysis**
   - PCA of RNA-seq samples
   - Sample-sample correlation heatmap
   - Replicate correlation checks
   - Global expression summaries across time

5. **Differential expression analysis**
   - Compares WT time points against WT ZT0.5
   - Uses Welch's t-test on log2 normalized expression as a teaching-friendly fallback
   - Applies Benjamini-Hochberg FDR correction
   - Generates DEG tables, volcano plots, and MA plots

6. **Rhythmicity analysis**
   - Fits a 24-hour harmonic regression model to each gene
   - Estimates amplitude, phase, model fit, adjusted p-value, and rhythmicity score
   - Identifies candidate rhythmic or diurnally regulated genes
   - Visualizes top rhythmic gene expression profiles and temporal heatmaps

7. **Co-expression analysis**
   - Computes gene-gene correlation among rhythmic candidates
   - Constructs co-expression networks using NetworkX
   - Clusters candidate rhythmic genes into temporal expression modules

8. **Functional interpretation**
   - Maps gene identifiers from `cdsID` to standard gene IDs
   - Performs exploratory KEGG pathway enrichment
   - Summarizes GO/product keyword categories
   - Interprets results in the context of photosynthesis, respiration, carbon metabolism, nitrogen metabolism, stress response, and light-dark regulation

## Key Results

- 24 RNA-seq samples were analyzed.
- 4038 genes remained after expression filtering.
- 135 candidate rhythmic or diurnally regulated genes were identified in WT.
- Candidate rhythmic genes represented approximately 3.3% of the filtered transcriptome.
- Many top rhythmic candidates showed strong 24-hour temporal structure and late-light estimated peak times.
- WT rhythmicity was stronger than Kai deletion rhythmicity for several candidate genes, suggesting possible Kai-associated temporal regulation.
- Co-expression analysis revealed multiple temporal modules with distinct light-dark expression patterns.
- KEGG enrichment did not reach strict FDR significance, but top exploratory pathways included oxidative phosphorylation, photosynthesis, and photosynthesis antenna proteins.
- Keyword-based annotation highlighted carbon metabolism, respiration/energy metabolism, stress response, nitrogen metabolism, and photosynthesis among candidate rhythmic genes.

## Biological Interpretation

The results suggest that *Synechocystis* sp. PCC 6803 coordinates transcriptional programs with light-dark timing. Candidate rhythmic genes were enriched for processes related to energy metabolism, photosynthesis, carbon utilization, and stress adaptation.

The `kaiAB1C1` deletion comparison suggested that some WT rhythmic expression patterns are weakened in the mutant, consistent with disruption of clock-associated regulation. However, several mutant dark-period samples showed lower replicate concordance, so mutant-specific conclusions should be interpreted cautiously.

Because the dataset was collected under light-dark cycling conditions, identified genes are best described as candidate rhythmic or diurnally regulated genes rather than definitive endogenous circadian genes.

# Circadian RNA-seq in Synechocystis

**Description:** Time-series RNA-seq analysis of rhythmic gene regulation in cyanobacteria.

## Overview

This project analyzes time-series transcriptomic data from *Synechocystis* sp. PCC 6803 to investigate rhythmic and temporally regulated gene expression under light-dark/circadian conditions.

The workflow uses a public GEO RNA-seq dataset and applies a reproducible computational biology pipeline including preprocessing, quality control, exploratory analysis, differential expression, rhythmicity modeling, co-expression analysis, and pathway-level interpretation.

The project is designed as a beginner-friendly but research-oriented bioinformatics portfolio project suitable for students interested in computational systems biology, transcriptomics, circadian biology, and cyanobacterial gene regulation.

## Project Title

**Circadian RNA-seq in Synechocystis**

## Short Description

Time-series RNA-seq analysis of rhythmic gene regulation in cyanobacteria.

## Research Question

Which genes and biological pathways show rhythmic or temporally regulated expression patterns across light-dark/circadian conditions in *Synechocystis* sp. PCC 6803?

## Dataset

- **Source:** Gene Expression Omnibus (GEO)
- **Accession:** GSE132275
- **Organism:** *Synechocystis* sp. PCC 6803 context
- **Data type:** RNA-seq processed count matrix
- **Samples:** 24
- **Conditions:** Wild type and `kaiAB1C1` deletion mutant
- **Time points:** ZT0.5, ZT5.5, ZT11.5, ZT12.5, ZT17.5, ZT23.5
- **Replicates:** 2 biological replicates per condition/time point

Processed normalized counts were used to keep the workflow reproducible and executable in Google Colab without requiring raw FASTQ alignment.

## Methods

The notebook performs the following analyses:

1. **Environment setup**
   - Installs and imports required Python libraries
   - Creates organized output folders
   - Sets reproducibility seeds

2. **Data acquisition**
   - Downloads processed GEO count data
   - Loads expression and annotation tables
   - Parses sample metadata from GEO sample names

3. **Preprocessing**
   - Removes missing values
   - Filters low-expression genes
   - Applies log2 transformation
   - Computes gene-wise z-scores for heatmaps

4. **Quality control and exploratory analysis**
   - PCA of RNA-seq samples
   - Sample-sample correlation heatmap
   - Replicate correlation checks
   - Global expression summaries across time

5. **Differential expression analysis**
   - Compares WT time points against WT ZT0.5
   - Uses Welch's t-test on log2 normalized expression as a teaching-friendly fallback
   - Applies Benjamini-Hochberg FDR correction
   - Generates DEG tables, volcano plots, and MA plots

6. **Rhythmicity analysis**
   - Fits a 24-hour harmonic regression model to each gene
   - Estimates amplitude, phase, model fit, adjusted p-value, and rhythmicity score
   - Identifies candidate rhythmic or diurnally regulated genes
   - Visualizes top rhythmic gene expression profiles and temporal heatmaps

7. **Co-expression analysis**
   - Computes gene-gene correlation among rhythmic candidates
   - Constructs co-expression networks using NetworkX
   - Clusters candidate rhythmic genes into temporal expression modules

8. **Functional interpretation**
   - Maps gene identifiers from `cdsID` to standard gene IDs
   - Performs exploratory KEGG pathway enrichment
   - Summarizes GO/product keyword categories
   - Interprets results in the context of photosynthesis, respiration, carbon metabolism, nitrogen metabolism, stress response, and light-dark regulation

## Key Results

- 24 RNA-seq samples were analyzed.
- 4038 genes remained after expression filtering.
- 135 candidate rhythmic or diurnally regulated genes were identified in WT.
- Candidate rhythmic genes represented approximately 3.3% of the filtered transcriptome.
- Many top rhythmic candidates showed strong 24-hour temporal structure and late-light estimated peak times.
- WT rhythmicity was stronger than Kai deletion rhythmicity for several candidate genes, suggesting possible Kai-associated temporal regulation.
- Co-expression analysis revealed multiple temporal modules with distinct light-dark expression patterns.
- KEGG enrichment did not reach strict FDR significance, but top exploratory pathways included oxidative phosphorylation, photosynthesis, and photosynthesis antenna proteins.
- Keyword-based annotation highlighted carbon metabolism, respiration/energy metabolism, stress response, nitrogen metabolism, and photosynthesis among candidate rhythmic genes.

## Biological Interpretation

The results suggest that *Synechocystis* sp. PCC 6803 coordinates transcriptional programs with light-dark timing. Candidate rhythmic genes were enriched for processes related to energy metabolism, photosynthesis, carbon utilization, and stress adaptation.

The `kaiAB1C1` deletion comparison suggested that some WT rhythmic expression patterns are weakened in the mutant, consistent with disruption of clock-associated regulation. However, several mutant dark-period samples showed lower replicate concordance, so mutant-specific conclusions should be interpreted cautiously.

Because the dataset was collected under light-dark cycling conditions, identified genes are best described as candidate rhythmic or diurnally regulated genes rather than definitive endogenous circadian genes.

## Requirements
The project is designed to run in Google Colab.
Main Python libraries:
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- scipy
- statsmodels
- plotly
- GEOparse
- networkx
- requests
- adjustText

## Reproducibility
The workflow uses fixed random seeds for reproducible PCA, clustering, and network layouts where applicable. All major intermediate and final outputs are exported as CSV files or PNG figures.

The analysis uses processed normalized counts from GEO. A more advanced publication-grade workflow would start from raw FASTQ files and include quality control, trimming, alignment or pseudoalignment, raw count generation, and DESeq2/edgeR-based modeling.

## Limitations

The dataset contains only two biological replicates per condition/time point.
Differential expression results have limited statistical power.
Some Kai deletion dark-period samples showed weaker replicate correlations.
Harmonic regression was applied to six time points, so phase estimates are approximate.
Light-dark cycling data cannot fully distinguish direct light responses from endogenous circadian regulation.
KEGG enrichment results were exploratory and did not pass strict FDR correction.

## Future Improvements
Potential extensions include:

- Performing raw FASTQ-based RNA-seq processing.
- Using DESeq2 or edgeR with a full time-by-condition design.
- Adding constant-light or constant-dark datasets to distinguish circadian from light-driven effects.
- Mapping genes to richer Cyanobase annotations.
- Performing formal GO enrichment using curated gene sets.
- Comparing rhythmic modules with known photosynthesis, metabolism, and clock-associated genes.

## Scientific Keywords
RNA-seq · transcriptomics · circadian biology · cyanobacteria · Synechocystis · systems biology · gene regulation · time-series analysis · co-expression networks · bioinformatics

## Citation
If using this project, please cite the GEO dataset:

GSE132275, Gene Expression Omnibus, National Center for Biotechnology Information.

## Author
Prepared as a computational systems biology and bioinformatics research portfolio project.



## Repository Structure

```text
.
├── notebook.ipynb
├── README.md
├── requirements.txt
├── results/
│   ├── candidate_rhythmic_genes_WT.csv
│   ├── WT_vs_kai_rhythmicity_comparison.csv
│   ├── rhythmic_gene_modules.csv
│   ├── coexpression_network_hubs.csv
│   └── WT_timepoint_differential_expression.csv
├── tables/
│   ├── sample_metadata.csv
│   ├── filtered_expression_matrix.csv
│   ├── log2_expression_matrix.csv
│   ├── WT_harmonic_rhythmicity_results.csv
│   └── KEGG_enrichment_rhythmic_genes.csv
└── plots/
    ├── pca_samples.png
    ├── sample_correlation_heatmap.png
    ├── volcano_WT_ZT12.5_vs_ZT0.5.png
    ├── temporal_heatmap_top_rhythmic_genes.png
    ├── coexpression_network.png
    └── KEGG_enrichment_barplot_with_FDR_line.png


