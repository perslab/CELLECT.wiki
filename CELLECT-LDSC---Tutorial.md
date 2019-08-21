
This example will run CELLECT on two GWAS summary stats and two small expression specificity inputs.

```
COMING SOONG

cd CELLECT
wget www.ssgac.com/some_sumstats.gz example/XXX.gwassumstats.gz
(munge?)
snakemake --use-conda --configfile -j example/cellect-ldsc.yml
```

```
TODO: add data/example/{...} containing example CELLEX output
TODO: add info for downloading 1 GWAS sum stat. 
TODO: add example/cellect-ldsc.yml config file with preconfigured variables
```
Running this command should take 5-15 minutes depending on the available number of cores on your system.

## Step 1: Download and process GWAS data

## Step 2: Run CELLECT-LDSC


## Output files
