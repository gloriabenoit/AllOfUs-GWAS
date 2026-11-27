# Running jobs

As mentionned in the [*Common Framework* section](framework.md), we will parallelize the GWAS using dsub.
Splitting the jobs like this allows for adjustments in the required ressources, as well as a quicker GWAS overall.

In total, we will run 22 jobs (one per chromosome) over 4 batches:

* Chromosomes 1 and 2
* Chromosomes 3 to 7
* Chromosomes 8 to 14
* Chromosomes 15 to 22

These groups were made based on the genetic files' sizes.
We will need more powerful virtual machines for bigger chromosomes, but they can still be run at the same time as the others.

All scripts should be stored in `src`, thus we start off by moving there.

```bash title="In a terminal"
cd src
```

## Notes on workflow engines

In the Researcher Workbench, multiple workflow engines are available:

* [dsub](https://github.com/DataBiosphere/dsub/tree/main)
* [Cromwell](https://cromwell.readthedocs.io/en/stable/)
* [Nextflow](https://docs.seqera.io/nextflow)

!!! info
    You can find more information on workflow engines in the workbench in the [official documentation on the matter](https://support.workbench.verily.com/docs/guides/workflows/workflows/).

These engines allow for parallelization of jobs across multiple VM.
However, job execution time involves more than just the speed of the command itself with time dedicated to locating the input, running the command and lastly delocalizing the output.

This means that execution time are actually longer when using workflow engines than when running a regular notebook.
We have also noticed that the tasks itself takes mare time than expected.

For all of those reasons, we will avoid using those engines entirely, and simply use [AoU Jupyter notebooks](https://support.workbench.verily.com/docs/guides/cloud_apps/cloud_app_types/jupyterlab/).

## GWAS command

The PLINK command we use is the same for every chromosome, only the files used change.
This means we can create one script that will work for every job.

Following a [study by Rivas and Chang in 2025](https://academic.oup.com/bioinformatics/article/41/3/btaf067/8008994), we will add the `qt-residualize` modifier to the `--glm` option, which performs a single regression on the covariates upfront, and then passes the phenotype residuals.

You can save the following code in a script named `plink_gwas.sh`:

```bash title="plink_gwas.sh"
#!/bin/bash

pheno=$1
chrom=$2
pop=$3
related=$4
pheno_path=$5
cov=$6

pfile="/home/jupyter/workspace/cdrv9/vwb-aou-datasets-controlled-v9/v9/wgs/short_read/snpindel/acaf_threshold/pgen/acaf_threshold.chr$chrom"
out="../res/gwas_$pheno.$chrom"

threads=8
mem=7000

echo "Processing chromosome: "${chrom}

time plink2 \
    --pfile $pfile \
    --no-psam-pheno \
    --chr $chrom \
    --keep $pop \
    --remove $related \
    --maf 0.01 \
    --geno 0.1 \
    --mind 0.1 \
    --glm 'qt-residualize' 'hide-covar' \
    --pheno iid-only ${INPUT_PHENO} \
    --no-input-missing-phenotype \
    --covar iid-only $cov \
    --covar-name PC1-PC20,Sex,Age,Age2 \
    --covar-variance-standardize \
    --threads $threads \
    --memory $mem \
    --out $out

ret=$?
echo "plink2 finished with exit code:"$ret
exit $ret
```

```bash title="run_gwas.sh"
#!/bin/bash

workspace="/home/jupyter/workspace"

pheno="BMI"
pheno_path="$workspace/gwas_tutorial/data/processed/$pheno.tsv"
pop="$workspace/gwas_tutorial/data/processed/europeans_other.txt"
related="$workspace/cdrv9/vwb-aou-datasets-controlled-v9/v9/wgs/short_read/snpindel/relatedness/relatedness_flagged_samples.tsv"
cov="$workspace/gwas_tutorial/data/processed/BMI.covariates.tsv"

for chrom in $(seq 1 22); do
    plink_gwas $pheno $chrom $pop $related $pheno_path $cov
done
```

```bash title="plink_gwas.sh"
#!/bin/bash

workspace="/home/jupyter/workspace"

pheno="BMI"
pheno_path="$workspace/gwas_tutorial/data/processed/$pheno.tsv"
pop="$workspace/gwas_tutorial/data/processed/europeans_other.txt"
related="$workspace/cdrv9/vwb-aou-datasets-controlled-v9/v9/wgs/short_read/snpindel/aux/relatedness/relatedness_flagged_samples.tsv"
cov="$workspace/gwas_tutorial/data/processed/BMI.covariates.tsv"

threads=4
mem=7000

for chrom in $(seq 1 22); do
    pfile="$workspace/cdrv9/vwb-aou-datasets-controlled-v9/v9/wgs/short_read/snpindel/acaf_threshold/pgen/acaf_threshold.chr$chrom"
    out="../res/gwas_$pheno.$chrom"

    plink2 \
        --chr $chrom \
        --pfile $pfile \
        --no-psam-pheno \
        --keep $pop \
        --remove $related \
        --maf 0.01 \
        --geno 0.1 \
        --mind 0.1 \
        --glm 'qt-residualize' 'hide-covar' \
        --pheno iid-only $pheno_path \
        --no-input-missing-phenotype \
        --covar iid-only $cov \
        --covar-name PC1-PC20,Sex,Age,Age2 \
        --covar-variance-standardize \
        --threads $threads \
        --memory $mem \
        --out $out
done
```
