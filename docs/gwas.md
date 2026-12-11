# Splitting jobs

As mentionned in the [*Common Framework* section](framework.md), we will parallelize the GWAS using dsub.
Splitting the jobs like this allows for a quicker GWAS overall.

## Tasks file

To run a batch job with dsub, instead of calling it repeatedly you can input a special file: the task file.
This file contains the variables, inputs, and outputs for each job in the batch.

To easily create these files, you can save the following code in a script named `bmi_task_file.py`:

```python title="bmi_task_file.py"
"""Create tasks file for BMI."""

import os

PHENOTYPE = "BMI"
NAME = f"gwas_{PHENOTYPE}"

DATASET=os.environ.get('DATASET_URL')
WORKSPACE=os.environ.get('WORKSPACE_BUCKET')

ANCESTRY_PATH = f"{WORKSPACE}/data/processed/europeans_other.txt"
PHENO_PATH = f"{WORKSPACE}/data/processed/{PHENOTYPE}.tsv"
RELATED_PATH = f"{DATASET}/v9/wgs/short_read/snpindel/aux/relatedness/relatedness_flagged_samples.tsv"
COV_PATH = f"{WORKSPACE}/data/processed/{PHENOTYPE}.covariates.tsv"

TASK_FILE = f"tasks/{PHENOTYPE}.tsv"
HEADER = ["--input INPUT_PGEN",
          "--input INPUT_PSAM",
          "--input INPUT_PVAR",
          "--input INPUT_ANC",
          "--input INPUT_PHENO",
          "--input INPUT_REL",
          "--input INPUT_COV",
          "--output-recursive OUTPUT_DIR",
          "--env OUTPUT_NAME",
          "--env CHR_NUM"]

def write_tasks(content, init=False):
    """Write into task file.

    Parameters
    ----------
    content : list
        Items to write.
    init : bool (optional)
        If true, intializes (overwrites) file.

    Returns
    -------
    tsv file
        Updated task file.
    """
    mode = 'a'
    if init:
        mode='w'
    with open(TASK_FILE, mode) as f_out:
        f_out.write(f"{'\t'.join(content)}\n")

def get_params(chrom):
    """Get parameters for a chromsome.

    Parameters
    ----------
    chrom : int
        Chromosome number.

    Returns
    -------
    list
        Chromosome-specific parameters.
    """
    # Inputs
    pfile_path = f"{DATASET}/v9/wgs/short_read/snpindel/acaf_threshold/pgen/acaf_threshold.chr{chrom}"
    inputs = [pfile_path + ext for ext in [".pgen", ".psam", ".pvar"]]
    inputs += [ANCESTRY_PATH, PHENO_PATH, RELATED_PATH, COV_PATH]

    # Outputs
    output_path = f"{WORKSPACE}/res/raw"
    outputs = [output_path,
               f"{NAME}.{chrom}"]
    
    # Other variables
    others = [str(chrom)]

    return inputs + outputs + others

# Create
write_tasks(HEADER, init=True)

# Fill
for chrom in range(1, 23):
    params = get_params(chrom)
    write_tasks(params)
```

Before we create the parameters, we need to first source `set_my_env.sh` in order to obtain values for `DATASET` and `WORKSPACE`.

```bash
source set_my_env.sh
python bmi_task_file.py
```

## PLINK command

The PLINK command we use is the same for every chromosome, only the files used change.
This means we can create one script that will work for every job.

Following a [study by Rivas and Chang in 2025](https://academic.oup.com/bioinformatics/article/41/3/btaf067/8008994), we will add the `qt-residualize` modifier to the `--glm` option, which performs a single regression on the covariates upfront, and then passes the phenotype residuals.

You can save the following code in a script named `plink_gwas.sh`:

```bash title="plink_gwas.sh"
#!/bin/bash

NB_T=8
MEM=7000
INPUT_FILE="${INPUT_PGEN%.pgen}"

echo "Processing chromosome: $CHR_NUM"
echo "plink2 --input: $INPUT_FILE"
echo "plink2 --output: $OUTPUT_NAME"

time plink2 \
        --pfile ${INPUT_FILE} \
        --no-psam-pheno \
        --chr ${CHR_NUM} \
        --keep ${INPUT_ANC} \
        --remove ${INPUT_REL} \
        --maf 0.01 \
        --geno 0.1 \
        --mind 0.1 \
        --glm 'qt-residualize' 'hide-covar' \
        --pheno 'iid-only' ${INPUT_PHENO} \
        --no-input-missing-phenotype \
        --covar 'iid-only' ${INPUT_COV} \
        --covar-name PC1-PC20,Sex,Age,Age2 \
        --covar-variance-standardize \
        --threads ${NB_T} \
        --memory ${MEM} \
        --out ${OUTPUT_DIR}/${OUTPUT_NAME}

ret=$?
echo "plink2 finished with exit code:"$ret
exit $ret
```

## dsub command

As mentionned previously, we will run 4 batches at the same time.

```bash title="dsub_gwas.sh"
# !/bin/bash

source set_my_env.sh
source aou_dsub.sh

phenotype="BMI"
name="gwas_$phenotype"

echo ""
echo "Phenotype $phenotype"
echo "Chromosome 1 to 22"
aou_dsub \
    --machine-type "n2-standard-8" \
    --disk-type=local-ssd \
    --name "$name.1-22" \
    --script plink_gwas.sh \
    --tasks "tasks/$phenotype.tsv"
```

## Running the GWAS

Lauching a dsub command outputs two commands: one to watch and one to cancel the job.
To follow our jobs more easily and not loose track of them after the analysis, we store those commands inside of a text file.

```bash
bash dsub_gwas.sh &> commands/watch_BMI.txt
```
