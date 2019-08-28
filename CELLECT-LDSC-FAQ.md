

# Speed

**Q**: CELLECT-LDSC seems to be hanging at `Building DAG of jobs...`.

**A**: Building the workflow DAG can take a long time if you are analyzing many cell-type annotations (and/or GWAS). We are working on optimizing the snakemake workflow to speed-up the DAG building step. In the meantime, building the DAG can be speed-up if disabling the heritability analysis mode. 


