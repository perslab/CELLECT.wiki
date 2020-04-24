## Table of contents

- [Technical notes](#technical-notes-on-the-workflow-regression-and-resource-usage): Technical notes on the workflow, regression and resource usage.
- [Runtime](#runtime): runtime estimation.
- [Citation](#citation): references and citation.

## Technical notes on the workflow, regression and resource usage

The CELLECT-LDSC workflow consists of the following three steps: 

1. generation of cell-type annotation files
2. computation of cell-type annotation LD scores
3. prioritizing cell-type annotations (i.e. fitting the regression)

**1. Generation of annotation files**: We create annotations (`.annot.gz` files) for each cell-type by assigning genes’ specificity values to genetic variants utilizing the `WINDOW_DEFINITION` of the genes’ transcribed regions. See above section on the `WINDOW_DEFINITION` parameter for details.


_Resource notes_: this may use considerable memory if analyzing many annotations. The step uses ~3-6 MB RAM per annotation per parallel process. So if analyzing 250 cell-type annotations and setting `-j 22`, you need approx 33 GB (`250 * 22 * 6 MB`) free RAM. The step is also I/O intensive because pybedtools will write many temporary files during annotation generation (Bedtools operations).

**2. Computation of LD scores**: CELLECT computes LD Scores for HapMap3 SNPs for each annotation using the recommended settings from the LDSC authors. 

_Resource notes_: This step takes up the majority of the computation time. This step is CPU intensive but has low memory and I/O footprint. Importantly, LD scores need only to be calculated once per expression specificity data input. The computation time per specificity input scales roughly with log(no. cell-type annotations).

**3. Prioritizing cell-type annotations**: For the cell-type prioritization analysis, CELLECT-LDSC uses S-LDSC to jointly fit a regression model the following annotations: (i) the cell-type annotation; (ii) all genes annotation (iii) the [baseline model v1.1](https://data.broadinstitute.org/alkesgroup/LDSCORE/readme_baseline_versions). For cell-type conditional analysis CELLECT adds (iv) the cell-type annotation conditioned on, when fitting the model. The regression is restricted to analyzing HapMap3 SNPs, excluding SNPs the major histocompatibility complex region (chr6:25Mb-34Mb).  The 'all genes' annotation is generated automatically for each dataset from the list of genes in the `SPECIFICITY_INPUT` file. For additional method details see Timshel (2020, bioRxiv) [**bioRxiv preprint link will be updated soon**].

_Resource notes_: CPU intensive step. The computation time scales linearly with: the number of GWAS traits and total number of cell-type annotations analyzed.


## Runtime

* Computation of LD scores takes the longest time but only needs to be done once per specificity input. 
* The computational time for `analysis_type=prioritization` or `analysis_type=conditional` generally scales linearly with the number of GWAS traits and cell-type annotations analyzed.
* If using LD-based windows instead of the default kb-defined windows the runtime may double or triple.
* Building the snakemake workflow DAG can take a long time if you are analyzing many cell-type annotations (and/or GWAS). You can be speed-up the DAG building step if disabling `analysis_type=heritability`.

Runtime examples:
* `analysis_type=prioritization`: 3 specificity inputs (~450 annotations total) takes ~ 2 hours using 80 parallel jobs (`-j 80` )
* `analysis_type=prioritization`: 1 specificity inputs (~100 annotations total) takes ~ 0.5 hour using 10 parallel jobs (`-j 10`)
* `analysis_type=conditional`: 1 specificity inputs (10 conditional annotations, with ~100 annotations in total) takes ~ 0.75 hour using 10 parallel jobs (`-j 10`)
* `analysis_type=heritability`: 1 specificity inputs (~10 annotations total) takes ~ 1 hour using 10 parallel jobs (`-j 10` )


## Citation
If you use CELLECT-LDSC, please cite:
- [Finucane (Nature Genetics, 2015): _Partitioning heritability by functional annotation using genome-wide association summary statistics_](https://www.nature.com/articles/ng.3404)
- [Timshel (bioRxiv, 2020): _Mapping heritability of obesity by cell types_](https://www.biorxiv.org/content/10.1101/2020.01.27.920033v1)

