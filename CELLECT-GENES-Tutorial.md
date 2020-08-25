This tutorial will take you through running CELLECT-GENES on two GWAS summary stats and two example expression specificity inputs.


### Tl;dr

Complete steps 0-2 of the [CELLECT-MAGMA Tutorial](https://github.com/perslab/CELLECT/wiki/CELLECT-MAGMA-Tutorial), then

```bash
conda activate <env_with_snakemake>

snakemake --use-conda -j -s cellect-genes.snakefile --configfile config.yml
```

### CELLECT GENES

Note that the remaining commands in the CELLECT-GENES workflow are also identical to those of CELLECT-MAGMA, except for substituting `cellect-genes.snakefile` for `cellect-magma.snakefile`. 

Remember, running CELLECT-GENES requires having the snakemake library available (e.g. activate an environment with snakemake installed).

The first time you run the workflow, snakemake will download and install local conda environments in `./.snakemake`. These environments ensure that all dependencies are correctly installed. CELLECT-GENES is unlikely to work without the `--use-conda` flag.

The above command is configured to output results in `./CELLECT-EXAMPLE`. To change this open the `config.yml` file and edit the `BASE_OUTPUT_DIR` to specify the output directory.

For each cell type, CELLECT-GENES outputs the set of genes that are both among the 1000 lowest MAGMA p-values and over the 90th percentile of cell type specific genes. These two cutoffs can be changed by editing the `N_GENES_MAGMA` and `PERCENTILE_CUTOFF_ESMU` parameters in the `config.yml` file.

The config file is preconfigured to prioritize the two CELLEX specificity inputs for each of the two GWAS datasets we just downloaded. 

Running the workflow should take 5-15 minutes depending on the available number of cores on your system. Here we run the workflow using all available cores on the computer (`-j`). If you wish to use only 4 cores, just pass the `-j 4` flag.

CELLECT-GENES uses the MAGMA workflow to generate gene p-values. If the MAGMA workflow has already been run, CELLECT-GENES will detect and use existing up-to-date outputs.

## Output files

In `./CELLECT-EXAMPLE/CELLECT-GENES/results/effector_genes.csv` you will see the following output:

gwas,specificity_id,annotation,gene_ensembl,gene_symbol,esmu_percentile,magma_gene_percentile,esmu,magma_gene_pval
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000163435,ELF3,99.15,98.23,0.98,9.6317e-17
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000162366,PDZK1IP1,98.72,98.38,0.97,2.8349999999999995e-17
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000173281,PPP1R3B,97.65,99.33,0.95,3.153099999999999e-27
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000173068,BNC2,96.98,98.08,0.94,3.87e-16
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000176046,NUPR1,95.69,99.65,0.92,2.0905e-33
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000196917,HCAR1,94.6,98.86,0.9,1.5067e-20
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000174992,ZG16,94.35,97.22,0.89,2.7316e-14
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000052344,PRSS8,93.68,99.05,0.88,2.2589e-22
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000122420,PTGFR,92.21,96.86,0.85,6.1861e-14
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000181019,NQO1,92.0,96.03,0.85,3.6373e-13
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000150281,CTF1,91.85,95.58,0.85,8.3845e-13
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000005243,COPZ2,91.33,96.21,0.84,2.716e-13
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000163521,GLB1L,91.02,95.12,0.83,2.0734e-12
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000177464,GPR4,90.35,98.83,0.82,2.4091e-20
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000162267,ITIH3,98.81,96.38,0.96,1.7109e-13
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000170549,IRX1,95.8,95.87,0.91,4.6565e-13



See [Input & Output](https://github.com/perslab/CELLECT/wiki/Input-&-Output) for a full description for the output files and [CELLECT MAGMA Docs](https://github.com/perslab/CELLECT/wiki/CELLECT-MAGMA-Docs) for technical notes.