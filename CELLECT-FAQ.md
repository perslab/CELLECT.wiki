
# Nomenclature

**Q**: what is meant by "annotation"?

**A**: We use the word "annotation" in two contexts:  
1) Genomic 'annotation'. A continuous or discrete feature that can be used 'annotate' or partition the genome. In CELLECT we use cell-type expression specificity to generate cell-type _annotations_ - the basic units of the CELLECT prioritization analysis.
2) 'Annotation' file (`.annot.gz` for CELLECT-LDSC or `.genes.annot` for CELLECT-MAGMA). If you are more curious, see the [LDSC documentation](https://github.com/bulik/ldsc/wiki/LD-Score-Estimation-Tutorial#step-1-creating-an-annot-file) or [MAGMA documentation](https://ctg.cncr.nl/software/MAGMA/doc/manual_v1.07.pdf) for details on the file format.

# Speed

**Q**: CELLECT seems to be hanging at `Building DAG of jobs...`.

**A**: Building the workflow DAG can take a long time if you are analyzing many cell-type annotations (and/or GWAS). We are working on optimizing the snakemake workflow to speed-up the DAG building step. In the meantime, building the DAG can be speed-up if disabling the heritability analysis mode (available in CELLECT-LDSC only). 
