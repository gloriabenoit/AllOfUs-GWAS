# Multiple phenotypes

Running multiple phenotypes in the same job allows for the preprocessing to be run only once, thereby saving time and cutting back on costs.
It is even more interesting for us considering the time dedicated to input localization when using dsub, which also can be done only once.

!!! warning
    Running multiple phenotypes at once should be done only when the populations and/or filters are the same.
    For instance, MAF filtering is only done once at the beginning so it's better to avoid mixing populations to not loose any important variant.

PLINK2 defaults to analyzing all phenotypes found in the phenotype file ([`--pheno` flag](https://www.cog-genomics.org/plink/2.0/input#pheno)).
This means you can simply add more columns to your phenotype file.

## Different phenotypes

If you have multiple phenotype file, you can easily merge them into one with the following code:

```python title="In a notebook"
"""Merge multiple phenotype files."""

import polars as pl
from functools import reduce

phenotypes = ["../data/processed/BMI.tsv",
              "../data/processed/Height.tsv"]
output = "../data/processed/Physical_measures.tsv"

dfs = [pl.read_csv(filename, separator="\t") for filename in phenotypes]
merged_df = reduce(lambda pheno, current: pheno.join(current, on="IID", how="full", coalesce=True), dfs)

merged_df.write_csv(output, separator="\t")
```

!!! tip
    Fully joining the dataframes prevents from loosing individuals not found in all cohorts.

## Stratified phenotypes

You may want to stratify a given phenotype, meaning divide it in groups based on an external variable like sex, age or another phenotype.
Then you can simply mark participants outside of your sub-cohort as null.

The following code is an example of sex-stratification:

```python title="In a notebook"
"""Merge multiple phenotype files."""

import polars as pl

bmi = pl.read_csv("../data/processed/BMI.tsv",
                  separator="\t")
participants = pl.read_csv("../data/raw/ALL.person_id.csv.gz", columns=["IID", "T_DISP_sex_at_birth"])
output = "../data/processed/sex_stratified_BMI.tsv"

df = bmi.join(participants, on="IID", how="semi")
df = df.with_columns(
    fBMI = pl.when(pl.col("T_DISP_sex_at_birth") == "Female")
        .then(pl.col("BMI"))
        .otherwise(pl.lit("NA")),
    mBMI = pl.when(pl.col("T_DISP_sex_at_birth") == "Male")
        .then(pl.col("BMI"))
        .otherwise(pl.lit("NA"))
).drop("T_DISP_sex_at_birth")

df.write_csv(output, separator="\t")
```
