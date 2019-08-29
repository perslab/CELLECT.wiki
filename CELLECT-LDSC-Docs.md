We here describe relevant information about parameters, input and output formats for CELLECT-LDSC.

## Input

The config file (`config-ldsc.yml`) is divided up into two categories:

### `ANALYSIS_TYPE`
Analysis type to run XXX.

**TODO**

### `SPECIFICITY_INPUT`
Expression specificity input.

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

### `GWAS_SUMSTATS`: GWAS summary statistics

Munged summary statistics for a given trait. See the CELLECT-LDSC tutorial for an example of munging summary statistics.

### `WINDOW_DEFINITION`

**TODO**

- `WINDOW_SIZE_KB` (default): CELLECT creates annotations for each cell-type by assigning genes’ specificity values to genetic variants utilizing a `WINDOW_SIZE_KB` kilobase (kb) windows of the genes’ transcribed regions.
- WINDOW_LD_BASED: CELLECT creates annotations for each cell-type by assigning genetic variants genes’ specificity values to  utilizing a
For both window definitions, if a variant overlaps with multiple genes within the window, CELLECT assigns the maximum specificity value. CELLECT results are generally robust to changes in window definition and size.


## Output

### `BASE_OUTPUT_DIR`: Output directory

This is a path to a directory where you would like your output to be saved. Ideally, use a path to a fast storage drive to speed up computation. **0.5-3 GBs of space are usually needed** for each specificity input but additional GWAS summary stats will not take up much more storage.

### Output files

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
└── pre-computation
    └── ....
```

Note that the generated output directories/files are dependent on what mode you run the workflow (e.g. prioritization, conditional or heritability). The `BASE_OUTPUT_DIR/results` contains combined result files across all specificity inputs and GWAS traits analyzed. These files are the most convenient to use for downstream analysis.


The full output directory for running prioritization mode only might look something like this:
```
<BASE_OUTPUT_DIR>
├── results
|   └──  prioritization.csv
├── out
│   └── prioritization
│       ├── mousebrain-test__BMI_Yengo2018.cell_type_results.tmp.txt
│       ├── mousebrain-test__BMI_Yengo2018.cell_type_results.txt
│       ├── mousebrain-test__BMI_Yengo2018.log
│       ├── mousebrain-test__EA3_Lee2018.cell_type_results.tmp.txt
│       ├── mousebrain-test__EA3_Lee2018.cell_type_results.txt
│       └── mousebrain-test__EA3_Lee2018.log
└── pre-computation
    ├── control.all_genes_in_dataset
    │   ├── all_genes_in_mousebrain-test.10.annot.gz
    │   ├── all_genes_in_mousebrain-test.10.l2.ldscore.gz
    │   ├── all_genes_in_mousebrain-test.10.l2.M
    │   ├── all_genes_in_mousebrain-test.10.l2.M_5_50
    │   ├── all_genes_in_mousebrain-test.10.log
    |   ....
    │   └── bed
    │       ├── log.mousebrain-test.make_annotation_value_sumstats.txt
    │       ├── mousebrain-test.all_genes_in_dataset.bed
    │       └── tmp
    ├── mousebrain-test
    │   ├── bed
    │   │   ├── log.mousebrain-test.make_annotation_value_sumstats.txt
    │   │   ├── mousebrain-test.ABC.bed
    |   |   ....
    │   │   └── tmp
    │   ├── mousebrain-test.COMBINED_ANNOT.10.annot.gz
    │   ├── mousebrain-test.COMBINED_ANNOT.10.l2.ldscore.gz
    │   ├── mousebrain-test.COMBINED_ANNOT.10.l2.M
    │   ├── mousebrain-test.COMBINED_ANNOT.10.l2.M_5_50
    │   ├── mousebrain-test.COMBINED_ANNOT.10.log
    |   .....
    │   └── per_annotation
    │       ├── mousebrain-test.10.log
    │       ├── mousebrain-test__ABC.10.annot.gz
    │       ├── mousebrain-test__ABC.10.l2.ldscore.gz
    │       ├── mousebrain-test__ABC.10.l2.M
    │       ├── mousebrain-test__ABC.10.l2.M_5_50
    |       .....
    ├── mousebrain-test.ldcts.txt
    └── multi_genesets
        ├── all_genes.multi_geneset.mousebrain-test.txt
        └── multi_geneset.mousebrain-test.txt

```

## Technical notes on the workflow, regression and resource usage

The CELLECT-LDSC workflow consists of the following three steps: 

1. generation of cell-type annotation files
2. computation of cell-type annotation LD scores
3. prioritizing cell-type annotations (i.e. fitting the regression)

**Generation of annotation files**: We create annotations (`.annot.gz` files) for each cell-type by assigning genes’ specificity values to genetic variants utilizing the `WINDOW_DEFINITION` of the genes’ transcribed regions. See above section on the `WINDOW_DEFINITION` parameter for details.


_Resource notes_: this may use considerable memory if analyzing many annotations. The step uses ~3-6 MB RAM per annotation per parallel process. So if analyzing 250 cell-type annotations and setting `-j 22`, you need approx 33 GB (`250 * 22 * 6 MB`) free RAM. The step is also I/O intensive because pybedtools will write many temporary files during annotation generation (Bedtools operations).

**Computation of LD scores**: CELLECT computes LD Scores for HapMap3 SNPs for each annotation using the recommended settings from the LDSC authors. 

_Resource notes_: This step takes up the majority of the computation time. This step is CPU intensive but has low memory and I/O footprint. Importantly, LD scores need only to be calculated once per expression specificity data input. The computation time per specificity input scales roughly with log(no. cell-type annotations).

**Prioritizing cell-type annotations**: For the cell-type prioritization analysis, CELLECT-LDSC uses S-LDSC to jointly fit a regression model the following annotations: (i) the cell-type annotation; (ii) all genes annotation (iii) the [baseline model v1.1](https://data.broadinstitute.org/alkesgroup/LDSCORE/readme_baseline_versions). For cell-type conditional analysis CELLECT adds (iv) the cell-type annotation conditioned on, when fitting the model. The regression is restricted to analyzing HapMap3 SNPs, excluding SNPs the major histocompatibility complex region (chr6:25Mb-34Mb).  The 'all genes' annotation is generated automatically for each dataset from the list of genes in the `SPECIFICITY_INPUT` file. For additional method details see Timshel (2019, bioRxiv) [**TODO: insert link to bioRxiv preprint**].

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
* `analysis_type=heritability`: 1 specificity inputs (~10 annotations total) takes ~ **XXX hours** using 80 parallel jobs


