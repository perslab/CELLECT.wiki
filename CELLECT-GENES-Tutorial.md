This tutorial will take you through running CELLECT-GENES on two GWAS summary stats and two example expression specificity inputs.


### Tl;dr

Complete steps 0-2 of the [CELLECT-MAGMA Tutorial](https://github.com/perslab/CELLECT/wiki/CELLECT-MAGMA-Tutorial), then

```bash
conda activate <env_with_snakemake>

snakemake --use-conda -j -s cellect-genes.snakefile --configfile config.yml
```

### CELLECT GENES

Note that the remaining commands in the CELLECT-GENES workflow are also identical to those of CELLECT-MAGMA, except for substituting `cellect-genes.snakefile` for `cellect-genes.snakefile`. 

Remember, running CELLECT-LDSC requires having the snakemake library available (e.g. activate an environment with snakemake installed:) 

The first time you run the workflow, snakemake will download and install local conda environments in `./.snakemake`. These environments ensure that all dependencies are correctly installed. CELLECT-GENES is unlikely to work without the `--use-conda` flag.

The above command is configured to output results in `./CELLECT-EXAMPLE`. To change this open the `config.yml` file and edit the `BASE_OUTPUT_DIR` to specify the output directory.

CELLECT-GENES is set to output the genes that are both among the 1000 lowest MAGMA p-values and whose high cell-type specificity is over the 90th percentile for a given cell type. These two cutoffs can be changed by editing the `N_GENES_MAGMA` and `PERCENTILE_CUTOFF_ESMU` parameters, respectively, in the `config.yml` file.

The config file is preconfigured to prioritize the two CELLEX specificity inputs for each of the two GWAS datasets we just downloaded. 

Running the workflow should take 5-15 minutes depending on the available number of cores on your system. Here we run the workflow using all available cores on the computer (`-j`). If you wish to use only 4 cores, just pass the `-j 4` flag.

CELLECT-GENES uses the MAGMA workflow to generate gene p-values. If the MAGMA workflow has already been run, CELLECT-GENES will detect up-to-date output files and skip unnecessary processes.

## Output files

In `./CELLECT-EXAMPLE/CELLECT-GENES/results/effector_genes.csv` you will see the following output:

gwas,specificity_id,annotation,gene_ensembl,gene_symbol,esmu_percentile,magma_gene_percentile,esmu,magma_gene_pval
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000163435,,99.14503816793892,98.23295692179005,0.9811168567066272,9.6317e-17
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000162366,,98.71755725190839,98.379339188624,0.9745661469737036,2.8349999999999995e-17
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000173281,,97.64885496183207,99.32559598494353,0.953933695317596,3.1530999999999995e-27
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000173068,,96.97709923664122,98.07611877875367,0.939980846548388,3.8700000000000003e-16
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000176046,,95.69465648854963,99.65495608531995,0.9150308631758574,2.0905e-33
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000196917,,94.59541984732824,98.85508155583437,0.8965483823590397,1.5067e-20
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000174992,,94.35114503816794,97.22396486825596,0.8936879805579054,2.7316e-14
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000052344,,93.67938931297711,99.04851526557925,0.883047444510992,2.2589e-22
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000122420,,92.21374045801527,96.86323713927227,0.8494711887313788,6.1861e-14
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000181019,,92.0,96.03199498117942,0.8478339581093763,3.6373e-13
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000150281,,91.8473282442748,95.58239230447512,0.8458244444370348,8.3845e-13
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000005243,,91.32824427480915,96.20974487662066,0.8392506997871922,2.716e-13
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000163521,,91.02290076335878,95.12233375156838,0.8335242826436493,2.0734e-12
BMI_Yengo2018,mousebrain-test,ABC,ENSG00000177464,,90.35114503816793,98.83416980342953,0.8216477645486641,2.4091e-20
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000162267,,98.80996653030867,96.37703889585947,0.9639892571226584,1.7109e-13
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000170549,,95.79769431015247,95.86992890004183,0.9051405055585132,4.6565e-13
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000171444,,95.64894012644105,96.56001672940192,0.9015197201527428,1.1764000000000002e-13
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000114790,,94.644849386389,97.077582601422,0.8848896536007416,3.6747000000000005e-14
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000138696,,93.78951283004835,97.62651610204935,0.8680576588183123,1.1211e-14
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000151322,,93.08293045741911,96.78481806775407,0.8542624188447006,7.5797e-14
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000104112,,92.48791372257344,97.3180677540778,0.8439945706588329,2.0984000000000002e-14
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000155511,,92.0416511714392,97.91928063571727,0.8350061806703821,1.8827999999999997e-15
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000134571,,91.22350316102641,99.17398578000837,0.8156396200002206,1.7801000000000002e-24
BMI_Yengo2018,mousebrain-test,ACBG,ENSG00000166278,,90.25660096690218,94.97595148473442,0.7882092363983719,2.5939e-12



See [Input & Output](https://github.com/perslab/CELLECT/wiki/Input-&-Output) for a full description for the output files and [CELLECT MAGMA Docs](https://github.com/perslab/CELLECT/wiki/CELLECT-MAGMA-Docs) for technical notes.