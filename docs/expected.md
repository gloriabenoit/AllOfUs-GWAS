# Expected runtime and cost

## Total cost

In this tutorial, we run a total of 22 jobs, one per chromosome.
After completion, the runtime for each of them is the following:

| Chrom. | Var. (Pre QC) | Var. (Post QC) | Total time (VM) | Regression time (PLINK only) |
|:------:|:-------------:|:--------------:|:---------------:|:----------------------------:|
|    1   |   4,792,392   |     769,606    |      21min      |             13min            |
|    2   |   5,146,957   |     825,827    |      22min      |             14min            |
|    3   |   4,229,765   |     700,498    |      19min      |             11min            |
|    4   |   4,232,258   |     722,226    |      18min      |             10min            |
|    5   |   3,883,935   |     638,511    |      16min      |             10min            |
|    6   |   3,733,692   |     666,025    |      17min      |             10min            |
|    7   |   3,528,508   |     584,428    |      15min      |             9min             |
|    8   |   3,347,761   |     539,030    |      13min      |             8min             |
|    9   |   2,694,863   |     431,155    |      12min      |             7min             |
|   10   |   2,991,943   |     506,527    |      13min      |             8min             |
|   11   |   2,935,528   |     490,243    |      13min      |             8min             |
|   12   |   2,849,035   |     478,680    |      13min      |             8min             |
|   13   |   2,110,938   |     365,576    |       9min      |             6min             |
|   14   |   1,939,641   |     327,207    |       9min      |             5min             |
|   15   |   1,796,321   |     284,853    |       8min      |             5min             |
|   16   |   1,977,954   |     300,932    |       9min      |             5min             |
|   17   |   1,774,503   |     269,098    |       8min      |             4min             |
|   18   |   1,670,057   |     282,586    |       7min      |             4min             |
|   19   |   1,407,440   |     233,904    |       7min      |             3min             |
|   20   |    1365,479   |     221,781    |       6min      |             3min             |
|   21   |    888,502    |     134,644    |       3min      |             2min             |
|   22   |    895,732    |     140,672    |       3min      |             2min             |

This tutorial uses a machine of type *n2-standard-8* of 8 cores and 32Gio of memory, costing **\$0.3884 per hour** (corresponding to the [rates](https://cloud.google.com/products/compute/pricing/general-purpose#n2-machine-types) as of December 2026).
We are also using a local ssd disk of 375Gio (minimum value), costing **\$0.00011 per Gio** (corresponding to the [rates](https://cloud.google.com/compute/disks-image-pricing?hl=fr#local-ssd) as of December 2026).

The whole GWAS should cost about **\$1.70** for a total execution time of 263 minutes.

## General information

The primary cost driver is typically the virtual machine (VM) itself. Additional charges will apply for persistent disk storage, networking, logging, and other cloud services depending on the workflow.

Compute charges generally begin when the cloud resources are provisioned and the virtual machine starts running, not when your analysis code begins doing useful work.
This means time spent starting up the VM, pulling containers, staging files, and shutting down resources can contribute to costs.

## Watching your spend report

It is actually possible to see a detailed spend reports while on initial credits.
To do so, you can follow these steps:

* Go to the home page of the [GCP Billing Console](https://console.cloud.google.com/billing)
* Open the project picker in the top left corner (*Select a project*)
* Select your workspace using the Google project ID (visible in the *Overview* tab of your workspace)
* Open the navigation bar in the top left corner
* Go to the *Billing* page
* Select *Go to linked billing account*

Here you will be able to see the total cost of your jobs.
Charges are incurred as cloud resources are consumed, but there is typically a delay before they appear in billing reports.
