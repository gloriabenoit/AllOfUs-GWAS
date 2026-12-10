# Covariates

Following the [All by All](https://allbyall.researchallofus.org/about) GWAS protocol, we will be using 23 covariates:

* First 20 ancestry-specific principal components
* Sex
* Age and Age$^2$

!!! Info
    For more details on the All by All GWAS protocol, you can check the featured workspace titled "*All of Us Tutorial Workspace: All by All (v8)*".

## General covariates file

We want to create a general covariates file that will be reusable for multiple analysis.
Therefore, we want to save values for the most participants possible using our *All participants* cohort.

### Exporting the individuals

The steps to export the data is the same as for the BMI phenotype (detailed in the under the [*Exporting the cohort* section of the *Phenotype* page](pheno.md#exporting-the-cohort)) with some differences.

Under *Common selections* in the left panel, we select only *Demographics* and keep only the following fields:

* PERSON_ID
* DATE_OF_BIRTH
* SEX_AT_BIRTH

Then we export it as a zipped CSV file, which will output one file in our *gwas_tutorial* bucket:

* *person* table: `<date>_<time>_<random_digits>_data_person-<Twelve 0>.csv.gz`

Lastly, we can rename it and move it to the correct directory:

```bash title="In a terminal"
mv *_data_person-000000000000.csv.gz data/raw/ALL.person_id.csv.gz
```

### Formatting the data

Participants ages are not saved in All of Us, only their birth date.
Although there is selectable variable called *Current Age* in the cohort builder, it is recomputed every time you call it.
Therefore, to keep the same values across analysis, we recommend to compute it as its value on **January 1, 2025**.
This dates corresponds to the cutoff date for [CDRv9](https://support.researchallofus.org/hc/en-us/articles/50653909888788-Our-Largest-Genomic-Dataset-Curated-Data-Repository-version-9), the version that we are using.

```python title="In a notebook"
"""Format covariates for all AoU participants by ancestry."""

import polars as pl
from datetime import datetime

pop = "EUR"

# Files
pcs = pl.read_csv(f"../../cdrv9/vwb_aou_allxall_v8/v8/pca/pca_{pop}_pruned_scores_full.txt.bgz",
                 separator="\t",
                 columns=["s"] + [f"PC{i}" for i in range(1, 21)])
participants = pl.read_csv("../data/raw/ALL.person_id.csv.gz").drop("sex_at_birth")

# Format sex and age
ref_v9 = datetime.strptime("2025-01-01 00:00:00 UTC", "%Y-%m-%d %H:%M:%S %Z")

info = participants.with_columns(
    Sex = pl.when(pl.col("T_DISP_sex_at_birth") == "Male")
        .then(1)
        .otherwise(pl.when(pl.col("T_DISP_sex_at_birth") == "Female")
            .then(2)
            .otherwise(pl.lit("NA"))),
    Age = (ref_v9 - pl.col("date_of_birth").str.to_datetime("%Y-%m-%d %H:%M:%S %Z")).dt.total_seconds() / (365 * 24 * 3600)
    ).drop("T_DISP_sex_at_birth", "date_of_birth")

info = info.with_columns(
    Age2 = pl.col("Age") ** 2
)

# Format covariates
cov = pcs.join(info, left_on="s", right_on="person_id", how="inner", coalesce=True).rename({"s": "IID"})
cov.write_csv(f"../data/processed/{pop}.covariates.tsv",
              separator="\t")
```

!!! warning
    Since All by All PCs were computed for v8 and we are working with v9, we loose some participants.

## Phenotype specific covariates file

Since BMI has the age at occurence, we will use this value rather than our computed age.

```python title="In a notebook"
"""Format BMI specific covariates."""

import polars as pl

cov = pl.read_csv("../data/processed/EUR.covariates.tsv",
                  separator="\t")
bmi = pl.read_csv("../data/raw/BMI.data.csv.gz")

# Keep one value
bmi = bmi.sort("measurement_type_concept_id", descending=True)
bmi = bmi.unique("person_id", keep="first", maintain_order=True)

# Add BMI value
cov_bmi = cov.join(bmi.select("person_id", "age_at_occurrence"), left_on="IID", right_on="person_id", how="inner").drop("Age", "Age2")
cov_bmi = cov_bmi.with_columns(
    Age2 = pl.col("age_at_occurrence") ** 2
).rename({"age_at_occurrence": "Age"})

cov_bmi.write_csv(f"../data/processed/BMI.covariates.tsv",
                  separator="\t")
```
