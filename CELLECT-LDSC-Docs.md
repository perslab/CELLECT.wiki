We here describe relevant information about parameters, input and output formats for CELLECT-LDSC.

## Table of contents

- [Input](#input): config file settings.
- [Output](#output): config file settings.
- [Technical notes](#technical-notes-on-the-workflow-regression-and-resource-usage): Technical notes on the workflow, regression and resource usage.
- [Runtime](#runtime): runtime estimation.


## Input

Here we describe selected parameters in the config file (`config-ldsc.yml`).

### `ANALYSIS_TYPE`
This parameter determines which analysis types will be run. You can run multiple analysis types in the same workflow.

- **`prioritization`**: Performs cell-type prioritization on all cell-types in the specificity input.
- **`conditional`**: Performs cell-type prioritization on all cell-types in the specificity input _conditioned_ on each cell-type listed in the `CONDITIONAL_INPUT` argument (see config file for details).
- **`heritability`**: Estimate the SNP heritability of cell-types listed in the `HERITABILITY_INPUT` argument (see config file for details). Note that your specificity values should be constrained to  **0-1** for this estimation to be valid. (Specificity input generated from CELLEX is constrained to 0-1.)
- **`heritability_intervals`**: Estimate the '_interval_ heritability' of the cell-types listed in the `HERITABILITY_INPUT`. The heritability is estimated for five equally spaced intervals of the cell-types' expression specificity values: (0-0.2], (0.2-0.4], (0.4-0.6], (0.6-0.8], (0.8-1], as well as the interval including zero values only ([0-0]). Specificity values must be constrained to 0-1.

### `SPECIFICITY_INPUT`
Path to the expression specificity input matrix containing the cell-types to analyze. 

- tabular file (csv delimiter). Genes in the first column and cell-type annotations in the subsequent columns
- cell-type annotation header names must not contain special characters, spaces or double underscores
- gene names must be in **Ensembl human** format.
- gene column header name (i.e. first column) can be named anything.

| **gene** 			  | **Bladder.bladder_cell**  | ... | **Trachea.mesenchymal_cell** |
|---------------------|---------------------------|-----|------------------------------|
| **ENSG00000081791** | 0.43                      | ... | 0.11                         |
| ...                 | ...                       | ... | ...                          |
| **ENSG00000101440** | 0.21                      | ... | 0.89                         |

NB: The specificity values should be between **0 and 1** if using CELLECT-LDSC to estimate cell-type annotation heritability.


We recommend using the python program [CELLEX](https://github.com/perslab/CELLEX) to generate the specificity input matrix. Specificity inputs can be generated easily:
```python
import cellex
eso = cellex.ESObject(df=sc_rnaseq_data, annotation=celltype_labels)
eso.compute()
eso.save('example/specificity_input_matrix.csv.gz')
```


### `GWAS_SUMSTATS`: GWAS summary statistics

Munged summary statistics for a given trait. See the [CELLECT-LDSC tutorial](https://github.com/perslab/CELLECT/wiki/CELLECT-LDSC-Tutorial) for an example of munging summary statistics. For a collection of GWAS data repositories, see our [GWAS-datasets wikipage](https://github.com/perslab/CELLECT/wiki/GWAS-datasets).


### `WINDOW_DEFINITION`
The `WINDOW_DEFINITION` parameters are used for mapping gene specificity values to SNPs.

- **`WINDOW_SIZE_KB`** (default): genes’ specificity values are assigned to SNPs utilizing a `WINDOW_SIZE_KB` kilobase (kb) windows of the genes’ transcribed regions.
- **`WINDOW_LD_BASED`**: genes’ specificity values are assigned to SNPs utilizing a LD-based loci (`r=0.5`).
For both window definitions, if a SNP overlaps with multiple genes within the window/loci, CELLECT assigns the maximum specificity value. CELLECT results are generally robust to changes in window definition and size.


## Output

### `BASE_OUTPUT_DIR`: Output directory

This is a path to a directory where you would like your output to be saved. Ideally, use a path to a fast storage drive to speed up computation. **0.5-3 GBs of space are usually needed** for each specificity input but additional GWAS summary stats will not take up much more storage.

### Output directory structure

The workflow generates the following output file structure:

```
<BASE_OUTPUT_DIR>
├── results
|   |── prioritization.csv
|   |── conditional.csv
|   |── heritability.csv
|   └── heritability_intervals.csv
├── out
│   |── prioritization
|   |   |── <specificity_input_id>-__<gwas_id>.cell_type_results.txt
|   |   └──....
│   ├── conditional
|   |   |── <specificity_input_id>-__<gwas_id>__CONDITIONAL__<conditional_celltype_annotation>.cell_type_results.txt
|   |   └──....
|   └── heritability
|       |── <specificity_input_id>-__<gwas_id>__<celltype_annotation>.results.txt
|       └──....
└── precomputation
    └── ....
```

Note that the generated output directories/files are dependent on what mode you run the workflow (e.g. prioritization, conditional or heritability). The `BASE_OUTPUT_DIR/results` contains combined result files across all specificity inputs and GWAS traits analyzed. These files are the most convenient to use for downstream analysis.


#### `prioritization.csv`
This file is generated if `prioritization: True` is specified in the config file under `ANALYSIS_TYPE`.

- `gwas`: GWAS study ID (specified in the config file)
- `specificity_id`: expression specificity dataset ID (specified in the config file)
- `annotation`: annotation ID (cell-type or tissue)
- `beta`: regression effect size estimate for given annotation. This represents the change in per-SNP heritability due to the given cell type annotation, beyond what is explained by the set of all genes and baseline model
- `beta_se`: standard error for the regression coefficient
- `pvalue`: p-value for the positive association between trait heritability and cell-type annotation values. More formally, it is the p-value from a one-sided test that `beta > 0`

For an example output file see [timshel-bmicelltypes/results/cellect_ldsc/prioritization.csv](https://github.com/perslab/timshel-bmicelltypes/blob/master/results/cellect_ldsc/prioritization.csv)
For an example plot of the output file, see [https://github.com/perslab/timshel-bmicelltypes/blob/master/src/publication/figs/fig_celltypepriori.tm.pdf).



#### `conditional.csv`
This file is generated if `conditional: True` is specified in the config file under `ANALYSIS_TYPE`.  

**The file contained the same columns as `prioritization.csv` but with an extra column** `conditional_annotation` listing the annotation conditioned on. For an example see [timshel-bmicelltypes/results/cellect_ldsc/conditional.csv](https://github.com/perslab/timshel-bmicelltypes/blob/master/results/cellect_ldsc/conditional.csv)

#### `heritability.csv`
This file is generated if `heritability: True` is specified in the config file under `ANALYSIS_TYPE`.  

- `gwas`: GWAS study ID (specified in the config file)
- `specificity_id`: expression specificity dataset ID (specified in the config file)
- `annotation`: annotation ID (cell-type or tissue)
- `Prop._SNPs`: 'annotation size' that measures the proportion of SNPs covered by the cell-type/tissue annotation (0 means no SNPs were covered by the annotation; 1 means all SNPs were covered)
- `Prop._h2`: proportion of trait SNP heritability explained by the annotation
- `Prop._h2_std_error`: standard error for the annotation's heritability estimate
- `h2_enrichment`: annotation heritability enrichment (Prop._h2/Prop._SNPs)
- `h2_enrichment_se`: standard error for the heritability enrichment
- `h2_enrichment_pvalue`: p-value for the heritability enrichment

For an example output file see [timshel-bmicelltypes/results/cellect_ldsc/heritability.csv](https://github.com/perslab/timshel-bmicelltypes/blob/master/results/cellect_ldsc/heritability.csv)
For an example plot of the output file, see [fig_conditional.pdf](https://github.com/perslab/timshel-bmicelltypes/blob/master/src/publication/figs/fig_celltypepriori_mb_conditional-4x6.pdf).

For details on the math and implementation of heritability estimation using S-LDSC, please see [LDSC Partitioned Heritability wiki](https://github.com/bulik/ldsc/wiki/Partitioned-Heritability), [Finucane, Nature Genetics 2015](https://www.nature.com/articles/ng.3404) and [Gazal, Nature Genetics 2017](https://www.nature.com/articles/ng.3954). 


#### `heritability_intervals.csv`
This file is generated if `heritability_intervals: True` is specified in the config file under `ANALYSIS_TYPE`.  

- `gwas`: GWAS study ID (specified in the config file)
- `specificity_id`: expression specificity dataset ID (specified in the config file)
- `annotation`: annotation ID (cell-type or tissue)
- `q`: this column lists the expression specificity interval. The five values and corresponding intervals are: `0`=[0-0], `1`=(0-0.2], `2`=(0.2-0.4], `3`=(0.4-0.6], `4`=(0.6-0.8], `5`=(0.8-1]
- `h2g`: heritability estimate
- `h2g_se`: standard error of the heritability estimate
- `prop_h2g`: same as `Prop._h2` in in `heritability.csv`
- `prop_h2g_se`: `Prop._h2_std_error` in in `heritability.csv`
- `enr`: same as `h2_enrichment` in in `heritability.csv`
- `enr_se`: same as `h2_enrichment_se` in in `heritability.csv`
- `enr_pval`: same as `h2_enrichment_pvalue` in in `heritability.csv`

For an example file see [timshel-bmicelltypes/results/cellect_ldsc/heritability_intervals.csv](https://github.com/perslab/timshel-bmicelltypes/blob/master/results/cellect_ldsc/heritability_intervals.csv). For an example plot of the output file, see [fig_h2_annotation_intervals.pdf](https://github.com/perslab/timshel-bmicelltypes/blob/master/src/publication/figs/fig_h2_annotation_intervals.som.fdr_celltypes.BMI_UKBB_Loh2018-HEIGHT_UKBB_Loh2018-WHRadjBMI_UKBB_Loh2018.pdf)

For details on the math and implementation of heritability estimation for 'annotation intervals', please see [LDSC Partitioned Heritability from Continuous Annotations wiki](https://github.com/bulik/ldsc/wiki/Partitioned-Heritability) and [Gazal, Nature Genetics 2017](https://www.nature.com/articles/ng.3954).  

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


