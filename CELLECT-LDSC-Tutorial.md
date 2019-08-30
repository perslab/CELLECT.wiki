This tutorial will take you through running CELLECT-LDSC on two GWAS summary stats and two example expression specificity inputs. 


### Tl;dr

```bash
cd ~/CELLECT
# ---------------------- STEP 1: prep GWAS data ----------------- #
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

# --- STEP 2: Generate cell-type specificity input using CELLEX --- #
(CELLEX specificity files have been pre-generated for this tutorial)

# ---------------------- STEP 3: run CELLECT-LDSC ----------------- #
conda activate <env_with_snakemake>

snakemake --use-conda -j -s cellect-ldsc.snakefile --configfile example/config-ldsc_example.yml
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

Munge the GWAS data. This step ensures that 1) the GWAS summary stats are correctly formatted; 2) we only analyze HapMap3 SNPs. We suggest using the script `ldsc/mtag_munge.py` for munging:

```bash
python ldsc/mtag_munge.py \
--sumstats example/GWAS_EA_excl23andMe.txt \
--merge-alleles data/ldsc/w_hm3.snplist \
--n-value 766345 \
--out example/EA3_Lee2018
```

you will essentially get the same results if using `ldsc/munge_sumstats.py` (just using `--N` instead of `--n-value` argument):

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

## Step 2: Generate cell-type specificity input using CELLEX

CELLECT uses cell-type specificity matrix files as input. We recommend using [CELLEX](https://github.com/perslab/CELLEX) to generate these files, which can be done in python in a few lines, e.g.:

```python
import cellex
eso = cellex.ESObject(df=mousebrain_sc_rnaseq_data, annotation=celltype_labels)
eso.compute()
eso.save('example/mousebrain-test.csv.gz')
```

Here we have pre-generated two example CELLEX specificity files for you:
[`example/mousebrain-test.csv.gz`](https://github.com/perslab/CELLECT/tree/master/example) and 
[`example/tabula_muris-test.csv`](https://github.com/perslab/CELLECT/tree/master/example) 
containing two cell-types from the [Mousebrain](http://mousebrain.org) dataset and five cell-types from the [Tabula Muris](http://tabula-muris.ds.czbiohub.org) dataset.


## Step 3: Run CELLECT-LDSC

Now we will run the workflow. Remember, running CELLECT-LDSC requires having the snakemake library available (e.g. activate an environment with snakemake installed: `conda activate <env_with_snakemake>`). Then run the workflow:

```
snakemake --use-conda -j -s cellect-ldsc.snakefile --configfile example/config-ldsc_example.yml
```


The first time you run the workflow, snakemake will download and install local conda environments in `./.snakemake`. These environments ensure that all dependencies are correctly installed. CELLECT-LDSC is unlikely to work without the `--use-conda` flag.


The above command is configured to output results in `./CELLECT-LDSC`. To change this open the `example/config-ldsc_example.yml` file and edit the `BASE_OUTPUT_DIR` to specify the output directory.

The config file is preconfigured to prioritize the two CELLEX specificity inputs for each of the two GWAS datasets we just downloaded.


Running the workflow should take 5-15 minutes depending on the available number of cores on your system. Here we run the workflow using all available cores on the computer (`-j`). If you wish to use only 4 cores, just pass the `-j 4` flag.

## Output files

In `./CELLECT-LDSC/results/prioritization.csv` you will see the following prioritization output:

**.............................INSERT TABLE HERE..............................**

See [CELLECT LDSC Docs](https://github.com/perslab/CELLECT/wiki/CELLECT-LDSC-Docs) for a full description for the output files.

