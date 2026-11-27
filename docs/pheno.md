# Phenotype

## Exporting the cohort

To save our BMI cohort into a file, we need to do a Data Snapshot.
In the ***Resources*** tab, select your *BMI* cohort and in the right panel click on "*Save data snapshot*".

Under *Common selections* in the left panel, we select only *Tables that contain cohort-defining criteria*.
In the righ panel, you will see a *Tables* column which corresponds to the tables we will output.
There you should only see *bmi*.

Not all fields are of interest to us, so we keep only a selection:

* PERSON_ID
* VALUE_NUMERIC
* AGE_AT_OCCURENCE
* MEASUREMENT_TYPE_CONCEPT_ID

We choose to export it only as a zipped CSV file and save it in our *gwas_tutorial* bucket.
This will output one file:

* *bmi* table: `<date>_<time>_<random_digits>_data_bmi-<Twelve 0>.csv.gz`

Once exported, it will be saved at the root of your workspace and you will need to launch an app to access it.
For ease of use, we will also rename the file and move them to a specific directory.

```bash title="In a terminal"
mv *_data_bmi-000000000000.csv.gz data/raw/BMI.data.csv.gz
```

## Formatting the data

We now need to process the data to make a phenotype file readable by PLINK.
The BMI data has two types of measurements:

* From physical examination (44818701)
* Patient self-report (32865)

We will keep participants with physical examination data first, and if they don't have that data, we will keep the value for the self-report.

```python title="In a notebook"
"""Format BMI phenotype data."""

import polars as pl

df = pl.read_csv("../data/raw/BMI.data.csv.gz")

# Keep one value
df = df.sort("measurement_type_concept_id", descending=True)
df = df.unique("person_id", keep="first", maintain_order=True)

bmi = df.select("person_id", "value_numeric").rename({"person_id": "IID", "value_numeric": "BMI"})

bmi.write_csv("../data/processed/BMI.tsv",
              separator="\t")
```
