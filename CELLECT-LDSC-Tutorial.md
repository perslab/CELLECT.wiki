This example will run CELLECT on two GWAS summary stats and two small expression specificity inputs.

### Tl;dr

```bash
wget https://portals.broadinstitute.org/collaboration/giant/images/c/c8/Meta-analysis_Locke_et_al%2BUKBiobank_2018_UPDATED.txt.gz -P example/
wget https://www.dropbox.com/s/ho58e9jmytmpaf8/GWAS_EA_excl23andMe.txt -P example/

conda env create -f ldsc/environment_munge.yml
conda activate ldsc_munge

python ldsc/mtag_munge.py \
--sumstats example/GWAS_EA_excl23andMe.txt \
--merge-alleles data/ldsc/w_hm3.snplist \
--n-value 766345 \
--out example/EA3_Lee2018

python ldsc/mtag_munge.py \
--sumstats example/Meta-analysis_Locke_et_al+UKBiobank_2018_UPDATED.txt.gz \
--a1 Tested_Allele \
--a2 Other_Allele \
--merge-alleles data/ldsc/w_hm3.snplist \
--out example/BMI_Yengo2018

conda activate <env_with_snakemake>

snakemake --use-conda -j -s cellect-ldsc.snakefile
```


### Step 0: Create conda environment for munging

Change to the CELLECT git repository root, e.g.:
```
cd ~/CELLECT
```

Create a new conda environment that has the correct package versions for GWAS munging:

```
conda env create -f ldsc/environment_munge.yml # creates 'ldsc_munge' environment 
conda activate ldsc_munge
```

### Step 1: Download and munge GWAS 

Download GWAS summary stats. Here we download the BMI GWAS from [Yengo (HMG, 2018)](https://academic.oup.com/hmg/article/27/20/3641/5067845) and Educational Attainment GWAS from [Lee (Nat. Gen., 2018)](https://www.nature.com/articles/s41588-018-0147-3).

```bash
wget https://portals.broadinstitute.org/collaboration/giant/images/c/c8/Meta-analysis_Locke_et_al%2BUKBiobank_2018_UPDATED.txt.gz -P example/
wget https://www.dropbox.com/s/ho58e9jmytmpaf8/GWAS_EA_excl23andMe.txt -P example/
```

Munge the GWAS data. We suggest using the script ldsc/mtag_munge.py for munging:

```bash
python ldsc/mtag_munge.py \
--sumstats example/GWAS_EA_excl23andMe.txt \
--merge-alleles data/ldsc/w_hm3.snplist \
--n-value 766345 \
--out example/EA3_Lee2018
```

you will essentially get the same results if using **munge_sumstats.py** (just using `--N` instead of `--n-value` argument):

```bash
python ldsc/munge_sumstats.py \
--sumstats example/GWAS_EA_excl23andMe.txt \
--merge-alleles data/ldsc/w_hm3.snplist \
--N 766345 \
--out example/EA3_Lee2018
```

Munge BMI GWAS: 
```bash
python ldsc/mtag_munge.py \
--sumstats example/Meta-analysis_Locke_et_al+UKBiobank_2018_UPDATED.txt.gz \
--a1 Tested_Allele \
--a2 Other_Allele \
--merge-alleles data/ldsc/w_hm3.snplist \
--out example/BMI_Yengo2018
```

## Step 2: Run CELLECT-LDSC

Now we will run the workflow. This requires having the snakemake library available, so you should activate an environment with snakemake installed: `conda activate <env_with_snakemake>`. You can also open the `config-ldsc.yml` and edit the `BASE_OUTPUT_DIR` to specify the output directory.

```
snakemake --use-conda -j -s cellect-ldsc.snakefile
```

Running this command should take 5-15 minutes depending on the available number of cores on your system. If this is the first time running the workflow, the conda environments will install before the workflow runs.

## Output files

See [CELLECT LDSC Docs](https://github.com/perslab/CELLECT/wiki/CELLECT-LDSC-Docs) for description for the output files.

