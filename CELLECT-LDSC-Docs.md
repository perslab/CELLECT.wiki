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
- **`heritability`**: Estimate the heritability of cell-types listed in the `HERITABILITY_INPUT` argument (see config file for details). Note that your specificity values should be constrained to  **0-1** for this estimation to be valid. (Specificity input generated from CELLEX is constrained to 0-1.)
- **`heritability_intervals`**: Estimate the '_interval_ heritability' of the cell-types listed in the `HERITABILITY_INPUT`. The heritability is estimated for five equally spaced intervals of the cell-type specificity values: (0-0.2], (0.2-0.4], (0.4-0.6], (0.6-0.8], (0.8-1], as well as the interval including zero values only ([0-0]). Again, specificity values must be constrained to 0-1.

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

Munged summary statistics for a given trait. See the CELLECT-LDSC tutorial for an example of munging summary statistics.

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
**TODO: insert example and describe headers**
**TODO: @Pascal: check for evt. conceptual misunderstandings and please feel free to rewrite subpar explanations**

- txt file (tab delimiter). Contains {Dataset id}__{annotation} on the first column, followed by statistics of the LDSC regression's coefficient. 
- `Coefficient`: LDSC regresses GWAS sumstats on SNP LD scores. The set of SNPs will be annotation-specific, hence this coefficient will be an estimation of how much this annotation contributes to per-SNP heritability for a given GWAS trait. 
- `Coefficient_std_error`: Standard error of our regression coefficient
- `Coefficient_P_value`: P-value tests whether the annotation contributes *significantly* to per-SNP heritability. (This is conditioned on the effects of the annotations in the baseline model <-- ved ikke helt om jeg skal inkludere det her)

This example sets the parameters as
- `SPECIFICITY_INPUT: id = tabula_muris`
- `ANALYSIS_TYPE: prioritization = True`
and uses the Educational Attainment GWAS sumstats (Lee et al, 2018).

| **Name** 	                         | **Coefficient**  | **Coefficient_std_error** | **Coefficient_P_value** |
|----------------------------------------|------------------|---------------------------|-------------------------|
| **tabula_muris__Marrow.naive_B_cell**  | 1.15e-08     | 3.27e-09	        | 2.20e-04            |
| ... | ... | ... | ... |
| **tabula_muris__Skin.leukocyte**       | -6.05e-09    | 2.57e-09              | 9.91e-01            |

#### `conditional.csv`
**TODO: insert example and describe headers**


- txt file (tab delimiter). Contains {Dataset id}__{annotation} on the first column, followed by statistics of the LDSC regression's coefficient, but now conditioned on another annotation. 
- `Coefficient`: Estimation of how much this annotation contributes to per-SNP heritability for a given GWAS trait, but with additional conditioning. 
- `Coefficient_std_error`: Standard error of our regression coefficient
- `Coefficient_P_value`: P-value tests whether the annotation contributes *significantly* to per-SNP heritability when conditioned on another annotation.

This example utilizes the following parameters and the analysis is conditioned on Brain Non-myeloid oligodendrocytes:

- `SPECIFICITY_INPUT: id = tabula_muris`
- `ANALYSIS_TYPE: prioritization = True`
- `ANALYSIS_TYPE: conditional = True`
- `CONDITIONAL_INPUT id: tabula_muris`
- `CONDITIONAL_INPUT annotations: 'Brain_Non-Myeloid.oligodendrocyte'`

| **Name** 	                         | **Coefficient**  | **Coefficient_std_error** | **Coefficient_P_value** |
|----------------------------------------|------------------|---------------------------|-------------------------|
| **tabula_muris__Marrow.naive_B_cell**  | 1.27e-08     | 1.48e-09	        | 5.23e-18            |
| ... | ... | ... | ... |
| **tabula_muris__Skin.leukocyte**       | -5.67e-09    | 2.53e-09	        | 9.87e-01            |

#### `heritability.csv`
**TODO PT: insert example and describe headers**

| **Category** 	                            | **Prop._SNPs**  | **Prop._h2** | **Prop._h2_std_error** | **Enrichment** | **Enrichment_std_error** | **Enrichment_p** | **Coefficient** | **Coefficient_std_error**  | **Coefficient_z-score**   |
|---|---|---|---|---|---|---|---|---|---|
| **tabula_muris__Marrow.naive_B_cell**   | 0.080           | 0.096        | 0.0051                 | 1.189            | 0.063                   | 0.003e-3        | 4.631e-9        | 2.417e-9     | 2.417e-9               | 1.92e-11         |
|...|...|...|...|...|...|...|...|...|...|
| **tabula_muris__Marrow.Skin.leukocyte** | 0.053           | 0.059        | 0.0036                 | 1.105            | 0.068                   | 1.646e-9        | 0.121           | -5.67e-09    | 2.473e-9               | 0.665             |



#### `heritability_intervals.csv`
**TODO PT: insert example and describe headers**

## Technical notes on the workflow, regression and resource usage

The CELLECT-LDSC workflow consists of the following three steps: 

1. generation of cell-type annotation files
2. computation of cell-type annotation LD scores
3. prioritizing cell-type annotations (i.e. fitting the regression)

**1. Generation of annotation files**: We create annotations (`.annot.gz` files) for each cell-type by assigning genes’ specificity values to genetic variants utilizing the `WINDOW_DEFINITION` of the genes’ transcribed regions. See above section on the `WINDOW_DEFINITION` parameter for details.


_Resource notes_: this may use considerable memory if analyzing many annotations. The step uses ~3-6 MB RAM per annotation per parallel process. So if analyzing 250 cell-type annotations and setting `-j 22`, you need approx 33 GB (`250 * 22 * 6 MB`) free RAM. The step is also I/O intensive because pybedtools will write many temporary files during annotation generation (Bedtools operations).

**2. Computation of LD scores**: CELLECT computes LD Scores for HapMap3 SNPs for each annotation using the recommended settings from the LDSC authors. 

_Resource notes_: This step takes up the majority of the computation time. This step is CPU intensive but has low memory and I/O footprint. Importantly, LD scores need only to be calculated once per expression specificity data input. The computation time per specificity input scales roughly with log(no. cell-type annotations).

**3. Prioritizing cell-type annotations**: For the cell-type prioritization analysis, CELLECT-LDSC uses S-LDSC to jointly fit a regression model the following annotations: (i) the cell-type annotation; (ii) all genes annotation (iii) the [baseline model v1.1](https://data.broadinstitute.org/alkesgroup/LDSCORE/readme_baseline_versions). For cell-type conditional analysis CELLECT adds (iv) the cell-type annotation conditioned on, when fitting the model. The regression is restricted to analyzing HapMap3 SNPs, excluding SNPs the major histocompatibility complex region (chr6:25Mb-34Mb).  The 'all genes' annotation is generated automatically for each dataset from the list of genes in the `SPECIFICITY_INPUT` file. For additional method details see Timshel (2019, bioRxiv) [**TODO: insert link to bioRxiv preprint**].

_Resource notes_: CPU intensive step. The computation time scales linearly with: the number of GWAS traits and total number of cell-type annotations analyzed.


## Runtime

**TODO IMPROVE**

* Computation of LD scores takes the longest time but only needs to be done once per specificity input. 
* The computational time for `analysis_type=prioritization` or `analysis_type=conditional` generally scales linearly with the number of GWAS traits and cell-type annotations analyzed.
* If using LD-based windows instead of the default kb-defined windows the runtime may double or triple.
* Building the snakemake workflow DAG can take a long time if you are analyzing many cell-type annotations (and/or GWAS). You can be speed-up the DAG building step if disabling `analysis_type=heritability`.

Runtime examples:
* `analysis_type=prioritization`: 3 specificity inputs (~450 annotations total) takes ~ 2 hours using 80 parallel jobs
* `analysis_type=prioritization`: 1 specificity inputs (~100 annotations total) takes ~ **XXX hours** using 80 parallel jobs
* `analysis_type=prioritization`: 1 specificity inputs (~100 annotations total) takes ~ 0.5 hour using 10 parallel jobs
* `analysis_type=conditional`: 1 specificity inputs (10 conditional annotations, with ~100 annotations in total) takes ~ 0.75 hour using 10 parallel jobs
* `analysis_type=heritability`: 1 specificity inputs (~10 annotations total) takes ~ **XXX hours** using 80 parallel jobs


