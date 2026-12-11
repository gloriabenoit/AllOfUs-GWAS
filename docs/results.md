# Formatting results

## Filtering variants with no values

In some cases, variant may not have any GWAS value.
We can filter those out based on the *ERRCODE* field of the output file.

You can save the following code in a script named `filter_variants.sh`:

```bash title="filter_variants.sh"
#!/bin/bash

phenotype="BMI"
name="gwas_$phenotype"
ext="linear" # File extension .linear or .logistic.hybrid

workspace="/home/jupyter/workspace/gwas_tutorial"

# Filtering variants
for chrom in {1..22}; do
    in="$workspace/res/raw/$name.$chrom.$phenotype.glm.$ext"
    out="$workspace/res/processed/$name.filtered.$chrom.$phenotype.glm.$ext"

    head -n 1 $in > $out
    awk -F"\t" -v var="\." '$17~var{print $0}' $in >> $out
done
```

Then you can simply run it:

```bash title="In a terminal"
bash filter_variants.sh
```

## Combining chromosomes

Since all of our results are separated across 22 files, we want to combine them into a single one.

You can save the following code in a script named `combine_res.sh`:

```bash title="combine_res.sh"
#!/bin/bash

phenotype="BMI"
name="gwas_$phenotype"
ext="linear" # File extension .linear or .logistic.hybrid

workspace="/home/jupyter/workspace/gwas_tutorial"
out="$workspace/res/processed/$name.filtered.$phenotype.tsv"

for chrom in {1..22}; do
    in="$workspace/res/processed/$name.filtered.$chrom.$phenotype.glm.$ext"

    if [ $chrom -eq 1 ]; then
        head -n1 $in > $out
    fi
    tail -n +2 $in >> $out
done
```

Lastly, you can combine your results with the following command:

```bash title="In a terminal"
bash combine_res.sh
```

!!! warning
    Downloading results from the workbench can be a bit tricky, especially for bigger files.
    You may want to keep one file per chromosome to more easily download them.
