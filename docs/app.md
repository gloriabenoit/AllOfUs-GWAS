# Launching an app

You can run all of the tutorial in a single app, launched via the *Apps* tab of the workspace after clicking on "*+ New app instance*", with the following configuration:

1. **Select app**: AoU Jupyter
2. **Choose config**: Default configuration *(This is changed in the following step)*
3. **Compute options**:
    * **Location**: *Any (If specified, avoid us-central1-a as it is the default and will be more crowded)*
    * **Machine**: General
        * **Machine type**: n1-highmem-4 (4 CPU, 2 core, 26 GB memory)
        * **Data disk size**: 100 *(Under tends to crash)*
    * **Autostop**:
        * **Hours** 0.25
        * **Duration unit**: Hours
4. **Review details**:
    * **Workbench ID (Required)**: GWAS_tutorial-BMI
    * **Instance name (Required)**: *Automatically generated name*
    * **Description**: Plink tutorial GWAS on BMI.

The estimated price is around **\$0.2366 per hour** (corresponding to the [rates](https://cloud.google.com/products/compute/pricing/general-purpose#n1-machine-types) as of December 2026).
However, since we don't need the full hour to run the code (only a few minutes) the final cost will be reduced.

Notebooks come with an array of already installed packages, but we will add the `polars` package for all of the preprocessing.

```bash title="In a terminal"
pip install polars
```

!!! warning
    Packages that do not come by default need to be reinstalled in any new app.
