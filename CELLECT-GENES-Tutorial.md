This tutorial will take you through running CELLECT-GENES on two GWAS summary stats and two example expression specificity inputs.

### About CELLECT-GENES

CELLECT-GENES is a workflow to identify genes 'driving' the prioritization of cell-types. These genes are found by intersecting the top specifically expressed genes with genes enriched for genetic signal.

### Tl;dr

**Preparation**: First you need to download and munge your GWAS. Do this by following steps 0 and 1 of the [CELLECT-LDSC Tutorial](https://github.com/perslab/CELLECT/wiki/CELLECT-LDSC-Tutorial#step-0-create-conda-environment-for-munging)

**Run**:
```bash
conda activate <env_with_snakemake>

snakemake --use-conda -j -s cellect-genes.snakefile --configfile config.yml
```

### CELLECT-GENES

Note that the remaining commands in the CELLECT-GENES workflow are also identical to those of CELLECT-MAGMA, except for substituting `cellect-genes.snakefile` for `cellect-magma.snakefile`. 

Remember, running CELLECT-GENES requires having the snakemake library available (e.g. activate an environment with snakemake installed).

The first time you run the workflow, snakemake will download and install local conda environments in `./.snakemake`. These environments ensure that all dependencies are correctly installed. CELLECT-GENES is unlikely to work without the `--use-conda` flag.

The above command is configured to output results in `./CELLECT-EXAMPLE`. To change this open the `config.yml` file and edit the `BASE_OUTPUT_DIR` to specify the output directory.

For each cell type, CELLECT-GENES outputs the set of genes that are both among the 1000 lowest MAGMA p-values and over the 90th percentile of cell type specific genes. These two cutoffs can be changed by editing the `N_GENES_MAGMA` and `PERCENTILE_CUTOFF_ESMU` parameters in the `config.yml` file.

The config file is preconfigured to prioritize the two CELLEX specificity inputs for each of the two GWAS datasets we just downloaded. 

Running the workflow should take 5-15 minutes depending on the available number of cores on your system. Here we run the workflow using all available cores on the computer (`-j`). If you wish to use only 4 cores, just pass the `-j 4` flag.

CELLECT-GENES uses the MAGMA workflow to generate gene p-values. If the MAGMA workflow has already been run, CELLECT-GENES will detect and use existing up-to-date outputs.

### Output files

In `./CELLECT-EXAMPLE/CELLECT-GENES/results/effector_genes.csv` you will see the following output:

```bash
gwas,specificity_id,annotation,gene_ensembl,gene_symbol,esmu_percentile,magma_gene_percentile,esmu,magma_gene_pval
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000163435,ELF3,99.15,98.23,0.98,9.6317e-17
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000162366,PDZK1IP1,98.72,98.38,0.97,2.8349999999999995e-17
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000173281,PPP1R3B,97.65,99.33,0.95,3.153099999999999e-27
```

**TODO: EXPLAIN HOW THE OUTPUT FILE CAN BE USED TO FIND RELEVANT GENES FOR A CELL-TYPE**

See [Input & Output](https://github.com/perslab/CELLECT/wiki/Input-&-Output) for a full description for the output files and [CELLECT MAGMA Docs](https://github.com/perslab/CELLECT/wiki/CELLECT-MAGMA-Docs) for technical notes.