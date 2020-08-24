This tutorial will take you through running CELLECT-LDSC on two GWAS summary stats and two example expression specificity inputs. 


### Tl;dr
```bash
cd ~/CELLECT
```
Run steps 0-2 of the [CELLECT-MAGMA Tutorial](https://github.com/perslab/CELLECT/wiki/CELLECT-MAGMA-Tutorial)

```bash
# ---------------------- STEP 3: run CELLECT-GENES ----------------- #
conda activate <env_with_snakemake>

snakemake --use-conda -j -s cellect-genes.snakefile --configfile config.yml
```

