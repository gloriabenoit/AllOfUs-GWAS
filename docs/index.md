# Running a GWAS on the All of Us Researcher Workbench

## Overview

This tutorial provides a step-by-step guide on the use of the [All of Us Researcher Workbench](https://workbench.researchallofus.org/) to perform a GWAS on All of Us data. We will run everything from the [workbench's web page](https://workbench.verily.com/).

This tutorial assumes that you already have a Controlled Tier Researcher Workbench account and have access to a workspace. If not, please [create an account](https://workbench.researchallofus.org/login), and once it has been validated log in to the [Researcher Workbench](https://workbench.verily.com/) with your All of Us credentials to start using the workbench.

!!! warning
    All of Us genomic data is **only** available through the **Controlled Tier** of the Researcher Workbench.
    Therefore it is mandatory in order to perform this tutorial.

This tutorial will guide you through every step needed in order to perform a basic GWAS using whole genome sequences for chromosome 1 to 22 with [PLINK2](https://www.cog-genomics.org/plink/2.0/). We will run 22 different GWAS, one for each chromosome, using [dsub](https://github.com/DataBiosphere/dsub) (Version *0.5.5* or above) and combine the results locally.

As an example, we will perform a linear regression on **Body Mass Index** (BMI, ID [903124](https://athena.ohdsi.org/search-terms/terms/903124)), computed for 574,677 participants, using genetic data from [Controlled Tier Dataset v9](https://support.researchallofus.org/hc/en-us/articles/360033200232-Data-Dictionaries) (Version *C2025Q4R6* released on 06/26/2026) and principal components from [All by All v8](https://support.researchallofus.org/hc/en-us/articles/27049847988884-Overview-of-the-All-by-All-tables-available-on-the-All-of-Us-Researcher-Workbench) (Version *C2024Q3R9* released on 02/20/2026).

!!! tip
    If this is your first time using the All of Us Researcher Workbench, please go to the following page titled [Understanding the workbench](workbench.md). It will take you through the fondamentals of the workbench, and will help you understand how and why everything works.

## Total cost

Please note, when first using your account you will have an initial credit of $300, which expire a year after you first signed in.
This is more than enough to run this tutorial in its entirety.

!!! info
    For more details on the total cost, please check the *[Expected runtime and cost](expected.md)* page.

## Additional resources

The official documentation, although very thorough, can be a lot to digest in one go.
This guide aims to serve as a stepping stone for a basic use of the All of Us Researcher Workbench.
It is meant to help you familiarize with the concepts to better understand how everything works.

Feel free to browse the [Featured Workspaces](https://support.researchallofus.org/hc/en-us/articles/360059633052-Featured-Workspaces) which store very specific information for a lot of use cases of the workbench.

## Acknowledgements

This tutorial was written by Gloria BENOIT, with the help of Océane LI and Véronique LEGRAND.
