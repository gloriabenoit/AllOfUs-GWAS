# Genetic data

All of Us genomic and multi-omic data include short read whole genome sequencing data, long read whole genome sequencing data, microarray genotyping array data, RNA sequencing data, and proteomics sequencing data.

We will run our GWAS on the ACAF threshold callset. It contains variants with a population-specific allele frequency greater than 1% or a population-specific allele count greater than 100 in any computed ancestry subpopulations. This short-read whole genome sequencing data is available in multiple formats: Hail MT, VCF, BGEN, PLINK format (`.bed`, `.bim` and `.fam`), PLINK2 format (`.pgen`, `.psam` and `.pvar`) and UCSC BED.

!!! info
    You can find more information in the [official documentation](https://support.researchallofus.org/hc/en-us/articles/49999549117588-How-the-All-of-Us-Genomic-and-multi-omics-data-are-organized), under *srWGS SNP & Indel smaller callsets*. You can also search for the specific bucket locations in the [Data Directory for CDRv9](https://docs.google.com/spreadsheets/d/1GKvrdnvOfzFW4yFveJL__c5mlZk_y6o7Pn8-8DZyYWs/edit?gid=183931508#gid=183931508).

The path to the genetic data chosen is the following:  
`vwb-aou-datasets-controlled/v9/wgs/short_read/snpindel/acaf_threshold/pgen/`
