# MAF filtering

Filtering over the MAF is common in GWAS, and can be done multiple ways in PLINK.

!!! note
    In PLINK summary statistics, the column *A1_FREQ* stores the allele frequency **re-computed** for the sample used.
    Finding MAF values lower than the threshold you have used is to be expected.

## In a specific population

The [`--maf` flag](https://www.cog-genomics.org/plink/2.0/filter#maf) filters out all variants with allele frequency below the provided threshold.
By itself, it will compute the frequency based on occurence in the entire sample: all individuals with WGS data.
We need to combine it with [`--keep`](https://www.cog-genomics.org/plink/2.0/filter#sample) to select individuals of a specific ancestry.

You can do this step at the same time as your GWAS, simply by adding `--maf` with your desired threshold.
This is what is done in the tutorial, in the [*Splitting jobs* page, under *PLINK command*](gwas.md#plink-command).

## With a specific set of variants

If you are always working with the same MAF filters and populations, it might be interesting for you to save the variant list rather than always recompute the frequency.

### Computing allele frequencies

The [`--freq` flag](https://www.cog-genomics.org/plink/2.0/basic_stats#freq) writes an empirical allele frequency report to a [`.afreq` file](https://www.cog-genomics.org/plink/2.0/formats#afreq).
Combined with [`--keep`](https://www.cog-genomics.org/plink/2.0/filter#sample), you can compute the frequency of every variant for a specific population.

```bash
plink2 \
    --pfile ${INPUT_FILE} \
    --chr $CHR_NUM \
    --keep ${INPUT_FILE_ANC} \
    --threads $NB_T \
    --memory $MEM \
    --freq \
    --out ${OUTPUT_FILE}
```

!!! note
    You can save this code inside a `.sh` bash and run it with dsub the [way you would for a GWAS](gwas.md#dsub-command).

### Thresholding the MAF

Although the [`--maf` flag](https://www.cog-genomics.org/plink/2.0/filter#maf) exists, it is computed after the allele frequency report is saved.
Therefore, we choose to manually select variants over the threshold.

In the report, results for variants with multiple alternative alleles are stored inside the same line, separated by commas.
We need to divide those to filter the variants.

!!! note
    In the following code, we assume that the allele frequency reports have been saved in `gwas-tutorial/data/processed/maf/` under `maf_<Population name>.<Chromosome number>.afreq`.

```python title="In a notebook"
"""Filter allele frequency report."""

import polars as pl

WORK_DIR = "../data/processed/maf"
POP = "eur"
THRESHOLD = 0.01

def get_var_over_maf(chrom):
    """Select variants over MAF threshold.

    Parameters
    ----------
    chrom : int
        Chromosome number.

    Returns
    -------
    polars.DataFrame
        Variants as rows and allele frequency report as columns.
    """
    filename = f"{WORK_DIR}/maf_{POP}.{chrom}.afreq"
    df = pl.read_csv(filename, separator="\t")

    # Divide frequency
    df = df.with_columns(
        pl.col("ALT").str.split(","),
        pl.col("ALT_FREQS").str.split(","),
    ).explode(["ALT", "ALT_FREQS"], empty_as_null=True)
    df = df.with_columns(pl.col("ALT_FREQS").cast(pl.Float64))
    df = df.filter(pl.col("ALT_FREQS") > THRESHOLD)

    return df

def save_unique_var(maf_per_chrom):
    """Save unique variants.

    Parameters
    maf_per_chrom : list of polars.DataFrame
        Allele frequency reports per chromosome.

    Returns
    -------
    txt file
        Unique variants.
    """
    maf_total = pl.concat(maf_per_chrom, how="vertical")
    unique_var = maf_total.select("ID").unique(maintain_order=True)
    unique_var.write_csv(f"{WORK_DIR}/{POP}.maf_over_{THRESHOLD}.txt",
                         include_header=False)

maf_per_chrom = []
for chrom in range(1, 23):
    maf_report = get_var_over_maf(chrom)
    maf_per_chrom.append(maf_report)
save_unique_var(maf_per_chrom)
```

We now have a list of unique variants across the genome with a MAF over a certain threshold for a specific population.

### Filtering variants in the GWAS

Then when running your GWAS, you can use [`--extract`](https://www.cog-genomics.org/plink/2.0/filter#variant) to keep only our selection of variants.

```bash
plink2 \
    --pfile ${INPUT_FILE} \
    --no-psam-pheno \
    --chr ${CHR_NUM} \
    --keep ${INPUT_ANC} \
    --extract ${INPUT_VAR} \
    --geno 0.1 \
    --mind 0.1 \
    --glm 'qt-residualize' 'hide-covar' \
    --pheno iid-only ${INPUT_PHENO} \
    --no-input-missing-phenotype \
    --covar iid-only ${INPUT_COV} \
    --covar-name PC1-PC16,Sex,Age \
    --covar-variance-standardize \
    --threads ${NB_T} \
    --memory ${MEM} \
    --out ${OUTPUT_FILE}
```
