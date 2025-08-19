# Acute Myeloid Leukemia Heatmap Analysis

This repository contains R code for performing clustering heatmap analysis on acute myeloid leukemia (AML) RNA-seq data. The analysis creates an annotated heatmap to visualize gene expression patterns and sample clustering in AML model mice under different treatment conditions.

## Overview

This analysis uses a dataset from [Shih et al., 2017](https://pubmed.ncbi.nlm.nih.gov/28193779/) containing 19 RNA-sequencing samples from acute myeloid leukemia model mice. The data examines different types of AML under controlled treatment conditions, including:

- **IDH2 mutant AML**: treated with vehicle or AG-221 (small molecule IDH2 inhibitor)
- **TET2 mutant AML**: treated with vehicle or 5-Azacytidine (Decitabine, hypomethylating agent)
- **Wild-type (WT)** controls

The original analysis was adapted from the [refine.bio-examples notebook](https://alexslemonade.github.io/refinebio-examples/03-rnaseq/clustering_rnaseq_01_heatmap.html) by CCDL for ALSF.

## Requirements

### Software
- **R** (version 3.6 or higher recommended)
- **RStudio** (optional but recommended for running R Markdown notebooks)

### R Packages

The following R packages are required and will be automatically installed if not present:

#### Core Packages
- `pheatmap` - for creating clustered heatmaps
- `magrittr` - for pipe operator functionality

#### Data Processing Packages
- `readr` - for reading TSV files
- `dplyr` - for data manipulation
- `tibble` - for data frame operations

#### Optional Packages
- `sessioninfo` - for session information reporting

### Installation

You can install the required packages manually using:

```r
install.packages(c("pheatmap", "magrittr", "readr", "dplyr", "tibble", "sessioninfo"))
```

The analysis script will automatically install `pheatmap` if it's not already installed.

## Data Requirements

### Input Files

The analysis expects the following data files in the `data/SRP070849/` directory:

1. **Gene Expression Matrix**: `SRP070849.tsv`
   - Tab-separated file with genes as rows and samples as columns
   - First column should contain gene identifiers
   - Pre-processed and quantile normalized data from refine.bio

2. **Metadata File**: `metadata_SRP070849.tsv`
   - Tab-separated file containing sample information
   - Must include columns:
     - `refinebio_accession_code` - sample identifiers
     - `refinebio_title` - sample descriptions (used for mutation type classification)
     - `refinebio_treatment` - treatment information

### Data Source

The dataset can be downloaded from:
- [refine.bio experiment page](https://www.refine.bio/experiments/SRP070849)
- Data comes pre-processed and quantile normalized

## Usage

### Directory Structure

The analysis will automatically create the following directory structure:

```
project/
├── data/
│   └── SRP070849/
│       ├── SRP070849.tsv
│       └── metadata_SRP070849.tsv
├── plots/
├── results/
└── analysis.Rmd
```

### Running the Analysis

1. **Prepare your environment**:
   ```r
   # Set working directory to project folder
   setwd("path/to/your/project")
   ```

2. **Place data files** in the `data/SRP070849/` directory

3. **Run the R Markdown notebook** or execute the code chunks sequentially

### Key Analysis Steps

1. **Setup**: Creates necessary directories and loads required libraries
2. **Data Import**: Reads gene expression matrix and metadata files
3. **Data Preparation**: Ensures sample order consistency between datasets
4. **Gene Selection**: Filters genes by variance (upper quartile)
5. **Metadata Annotation**: Prepares sample annotations for heatmap
6. **Heatmap Generation**: Creates clustered, annotated heatmap
7. **Output Saving**: Saves results and plots

## Output Files

### Results
- `results/top_90_var_genes.tsv` - Filtered gene expression data (upper quartile variance)

### Plots
- `plots/aml_heatmap.png` - Annotated clustered heatmap

## Customization Options

### Gene Selection Criteria
You can modify the gene selection approach by changing the variance filtering:

```r
# Current: upper quartile variance
upper_var <- quantile(variances, 0.75)

# Alternative: top 500 most variable genes
# df_by_var <- expression_df[order(variances, decreasing = TRUE)[1:500], ]
```

### Heatmap Appearance
Customize the heatmap by modifying `pheatmap()` parameters:

```r
pheatmap(
    df_by_var,
    cluster_rows = TRUE,           # Cluster genes
    cluster_cols = TRUE,           # Cluster samples  
    show_rownames = FALSE,         # Hide gene names
    annotation_col = annotation_df, # Sample annotations
    main = "Custom Title",         # Plot title
    scale = "row",                 # Scaling method
    colorRampPalette(c("blue", "white", "red"))(50) # Custom colors
)
```

### Output Formats
Change output format by modifying the save function:

```r
# JPEG output
jpeg("plots/heatmap.jpg", width = 800, height = 600)

# PDF output  
pdf("plots/heatmap.pdf", width = 10, height = 8)

# TIFF output
tiff("plots/heatmap.tiff", width = 800, height = 600)
```

## Troubleshooting

### Common Issues

1. **File not found errors**: Ensure data files are in the correct `data/SRP070849/` directory
2. **Package installation failures**: Try installing packages individually with `install.packages()`
3. **Memory issues with large datasets**: Consider filtering to fewer genes or samples
4. **Column name mismatches**: Verify that sample IDs match between expression data and metadata

### Data Validation

The analysis includes validation steps:
- Checks sample order consistency between expression data and metadata
- Uses `all.equal()` to verify matching sample identifiers

## References

- Shih, A. H., et al. (2017). Combination targeted therapy to disrupt aberrant oncogenic signaling and reverse epigenetic dysfunction in IDH2- and TET2-mutant acute myeloid leukemia. *Cancer Discovery*, 7(5), 494-505. [PubMed](https://pubmed.ncbi.nlm.nih.gov/28193779/)

- Original analysis from [refine.bio-examples](https://alexslemonade.github.io/refinebio-examples/03-rnaseq/clustering_rnaseq_01_heatmap.html)

- Data processed by [refine.bio](https://www.refine.bio/)

## License

This analysis is adapted from the CCDL for ALSF refine.bio-examples repository. Please refer to the original repository for licensing information.

## Support

For questions about:
- **Data**: Visit [refine.bio](https://www.refine.bio/)
- **Original analysis**: See [refine.bio-examples](https://github.com/AlexsLemonade/refinebio-examples)
- **Technical issues**: Check R package documentation or create an issue in this repository