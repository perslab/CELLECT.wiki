We here describe relevant information about parameters, input and output formats for CELLECT-LDSC.

## Input and outputs

The config file (`config-ldsc.yml`) is divided up into two categories:

* RUN-SPECIFIC: These variables can change from run-to-run and affect how CELLECT processes its input data.
* CONSTANTS: These variables include things like paths to CELLECT data and libraries that generally do not need to be changed. 

### `SPECIFICITY_INPUT`: Expression specificity

This is one or several matrices containing genes in the index/first column and annotations in the subsequent columns. The gene names must be in **Ensembl human** format. The specificity values in should be between **0 and 1** if using CELLECT-LDSC to estimate cell-type annotation heritability.

| **gene** 			  | **Bladder.bladder_cell**  | ... | **Trachea.mesenchymal_cell** |
|---------------------|---------------------------|-----|------------------------------|
| **ENSG00000081791** | 0.43                      | ... | 0.11                         |
| ...                 | ...                       | ... | ...                          |
| **ENSG00000101440** | 0.21                      | ... | 0.89                         |


### `GWAS_SUMSTATS`: GWAS summary statistics

This must be one of several already munged (using the `munge-sumstats.py` script found in LD score regression) summary statistics for a given trait.


### `BASE_OUTPUT_DIR`: Output directory

This is a path to a directory where you would like your output to be saved. Ideally, use a path to a fast storage drive to speed up computation. **2-3 GBs of space are usually needed** for each Specificity Input but additional GWAS summary stats will not take up much more storage.

## Notes on the regression and workflow

The CELLECT-LDSC workflow consists of the following three steps: 

1. generation of annotation files
2. computation of annotation LD scores
3. fitting the regression (i.e. estimating annotation model coefficients). 

**Generation of annotation files**: We create annotations for each cell-type by assigning genes’ ESμ values to genetic variants utilizing a 100 kilobase (kb) window (as the default setting) of the genes’ transcribed regions. When a variant overlaps with multiple genes within the window, CELLECT assigns the maximum ESμ value. CELLECT results are generally robust to changes in window size.

**Computation of annotation LD scores**: CELLECT computes LD Scores for HapMap3 SNPs for each annotation using the recommended settings from the LDSC authors.

**Fitting the regression**: For the cell-type prioritization analysis, CELLECT-LDSC uses S-LDSC to jointly fit a regression model the following annotations: (i) the cell-type annotation; (ii) all genes annotation (iii) the [baseline model v1.1](https://data.broadinstitute.org/alkesgroup/LDSCORE/readme_baseline_versions). For cell-type conditional analysis CELLECT adds (iv) the cell-type annotation conditioned on, when fitting the model. The regression is restricted to analyzing HapMap3 SNPs, excluding SNPs the major histocompatibility complex region (chr6:25Mb-34Mb).  The 'all genes' annotation is generated automatically for each dataset from the list of genes in the `SPECIFICITY_INPUT` file.


For addtional method details see Timshel (2019, bioRxiv) [TODO: insert link to bioRxiv preprint].