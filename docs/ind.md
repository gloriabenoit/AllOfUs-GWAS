# Individual ids

## Selecting an ancestry

Running a GWAS on a specific population helps reduce the bias caused by population stratification. It is therefore an important step.

To filter out individuals based on their ethnic background, we will not use the race or ethnicity displayed in the demographics table but rather the predicted ancestries based on a 1000G PCA projection of AllOfUs participants: `vwb-aou-datasets-controlled/v9/wgs/short_read/snpindel/aux/ancestry/ancestry_preds.tsv`.

!!! info
    You can find more information in the [official documentation](https://support.researchallofus.org/hc/en-us/articles/49999549117588-How-the-All-of-Us-Genomic-and-multi-omics-data-are-organized), under *srWGS genetic ancestry*.

Genetic ancestry is inferred by measuring the genetic similarity of each participant
to 6 global reference populations: African (afr), American (amr), East Asian (eas), European (eur), Middle Eastern (mid) and South Asian (sas).

This information is stored in two columns:

* *ancestry_pred*: Ancestry predicted by the highest probability
* *ancestry_pred_other*: Ancestry predicted by the highest probability **if it is above 0.75** else it is *other* (oth)

We will use the latter as it is a more strict definition of the ancestry.

```bash title="In a terminal"
pop_code="eur"
pop_name="europeans_other"
population="/home/jupyter/workspace/cdrv9/vwb-aou-datasets-controlled-v9/v9/wgs/short_read/snpindel/aux/ancestry/ancestry_preds.tsv"

awk -F"\t" -v var="$pop_code" '$5~var{print $1}' $population > data/processed/$pop_name.txt
```

## Removing related individuals

Not all AoU participants are unrelated. In fact, a number of samples are actually in kinship with eachother.
To account for this and avoid introducing unnecessary bias in our analysis, we want to remove related individuals.

Using the [maximal independent set](https://en.wikipedia.org/wiki/Maximal_independent_set), they have computed a list of related samples to remove in order to keep the most individuals.
This list contains **42,863 samples** and its path is the following: `vwb-aou-datasets-controlled/v9/wgs/short_read/snpindel/aux/relatedness/relatedness_flagged_samples.tsv`

!!! info
    You can find more information on the computed relatedness in the [All of Us Genomics & Multi-omics Quality Report](https://support.researchallofus.org/hc/en-us/articles/50655639562900-All-of-Us-Genomics-Multi-omics-Quality-Report), under *Appendix J*.
