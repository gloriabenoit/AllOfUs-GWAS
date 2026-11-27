# Running multiple phenotypes

PLINK2 defaults to analyzing all phenotypes found in the phenotype file ([`--pheno` flag](https://www.cog-genomics.org/plink/2.0/input#pheno)).
This is particularly useful in our context since it means that we can run multiple GWAS in the same virtual machine, thus cutting back on costs.

!!! warning
    Running multiple phenotypes at once can be done only when the populations and/or filters are the same.
    For instance, MAF filtering is only done once at the beginning so it's better to avoid mixing populations to not loose any important variant.

## Phenotype file

Running multiple phenotypes at once is not harder than running one.
The only difference between running one and multiple phenotype is the number of columns in the phenotype file.

If you have multiple phenotype file, you can easily merge them into one with the following code:

```python title="In a notebook"
"""Merge multiple phenotype files."""
import polars as pl
from functools import reduce

phenotypes = ["../data/processed/BMI_under_35.tsv",
              "../data/processed/BMI_over_35.tsv"]
output = "../data/processed/all_BMI.tsv"

dfs = [pl.read_csv(filename, separator="\t") for filename in phenotypes]
merged_df = reduce(lambda pheno, current: pheno.join(current, on="IID", how="full", coalesce=True), dfs)

merged_df.write_csv(output, separator="\t")
```

!!! tip
    Fully joining the dataframes prevents from loosing individuals not found in all cohorts.

## Tasks file

Since the number of output files changed, we also need to update the [creation of the tasks file](gwas.md#tasks-file) for dsub.

The following code allows for easy writing of the tasks file, no matter the number of phenotypes.

```python title="In a notebook"
"""Create tasks file for multiple phenotypes at once."""

import os

PHENOTYPE = "BMI"
NAME = f"gwas_{PHENOTYPE}"
PHENOTYPES = {"BMI_under_35": "linear",
              "BMI_over_35": "linear"} # linear or logistic.hybrid

DATASET=os.environ.get('DATASET_URL')
WORKSPACE=os.environ.get('WORKSPACE_BUCKET')

ANCESTRY_PATH = f"{WORKSPACE}/data/processed/europeans_other.txt"
PHENO_PATH = f"{WORKSPACE}/data/processed/{PHENOTYPE}.tsv"
COV_PATH = f"{WORKSPACE}/data/processed/{PHENOTYPE}.recomputed_covariates.tsv"

TASKS_OUTPUT = [f"tasks/{NAME}.{group}.tsv" for group in ["1-2", "3-7", "8-14", "15-22"]]


def get_header():
    # Genetic data
    header = ["--input INPUT_PGEN",
              "--input INPUT_PSAM",
              "--input INPUT_PVAR"]

    # Ancestry file
    header += ["--input INPUT_ANC"]

    # Phenotype file
    header += ["--input INPUT_PHENO"]

    # Covariates file
    header += ["--input INPUT_COV"]

    # Output file (One per phenotype and a log)
    header += [f"--output OUTPUT_RES{i}" for i in range(1, len(PHENOTYPES) + 1)]
    header += ["--output OUTPUT_LOG"]

    # Chromosome value
    header += ["--env CHR_NUM"]

    return header

def init_tasks(filename):
    """Initialize task file.

    Parameters
    ----------
    filename : str
        Task file path.

    Returns
    -------
    tsv file
        Header for task parameters
    """
    header = get_header()
    with open(filename, 'w') as f_out:
        f_out.write(f"{'\t'.join(header)}\n")

def get_tasks(chrom):
    """Get corresponding task file.

    Parameters
    ----------
    chrom : int
        Chromosome number.

    Returns
    -------
    str
        Task file path.
    """
    if chrom <= 2:
        return TASKS_OUTPUT[0]
    if chrom <= 7:
        return TASKS_OUTPUT[1]
    if chrom <= 14:
        return TASKS_OUTPUT[2]
    return TASKS_OUTPUT[3]

def get_params(chrom):
    pfile_path = f"{DATASET}/v9/wgs/short_read/snpindel/acaf_threshold/pgen/acaf_threshold.chr{chrom}"

    # Inputs
    inputs = [pfile_path + ext for ext in [".pgen", ".psam", ".pvar"]]
    inputs += [ANCESTRY_PATH, VARIANTS_PATH, PHENO_PATH, COV_PATH]

    # Outputs
    output_path = f"{WORKSPACE}/res/{NAME}.{chrom}"
    outputs = [f"{output_path}.{pheno}.glm.{reg}" for pheno, reg in PHENOTYPES.items()]
    outputs += [f"{output_path}.log",
               str(chrom)]
    return inputs, outputs

def add_params(chrom):
    """Add parameters to task file.

    Parameters
    ----------
    chrom : int
        Chromosome number.

    Returns
    -------
    tsv
        Updated task file with parameters for the chromosome specified.
    """
    filename = get_tasks(chrom)
    inputs, outputs = get_params(chrom)

    # Append to file
    with open(filename, 'a') as f_out:
        f_out.write(f"{'\t'.join(inputs + outputs)}\n")

# Create
for filename in TASKS_OUTPUT:
    init_tasks(filename)

# Fill
for chrom in range(1, 23):
    add_params(chrom)
```
