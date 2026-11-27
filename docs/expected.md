# Expected runtime and cost

In this tutorial, we run a total of 22 jobs, one per chromosome.

After completion, the runtime for each of them is the following:

| Chrom. | Var. (Pre QC) | Var. (Post QC) | Total time (VM) | Regression time (PLINK only) |
|:------:|:-------------:|:--------------:|:---------------:|:----------------------------:|
|    1   |   4,792,392   |     769,632    |      07h55      |             04h11            |
|    2   |   5,146,957   |     825,797    |      07h44      |             04h17            |
|    3   |   4,229,765   |     700,466    |      07h25      |             04h08            |
|    4   |   4,232,258   |     722,233    |      07h32      |             04h13            |
|    5   |   3,883,935   |     638,514    |      06h36      |             03h25            |
|    6   |   3,733,692   |     666,014    |      06h48      |             03h33            |
|    7   |   3,528,508   |     584,450    |      06h16      |             03h05            |
|    8   |   3,347,761   |     539,025    |      06h50      |             03h32            |
|    9   |   2,694,863   |     431,184    |      05h47      |             03h05            |
|   10   |   2,991,943   |     506,581    |      06h33      |             03h17            |
|   11   |   2,935,528   |     490,286    |      06h30      |             03h30            |
|   12   |   2,849,035   |     478,685    |      05h54      |             03h08            |
|   13   |   2,110,938   |     365,535    |      03h43      |             01h34            |
|   14   |   1,939,641   |     327,201    |      03h31      |             01h37            |
|   15   |   1,796,321   |     284,836    |      03h33      |             01h25            |
|   16   |   1,977,954   |     300,946    |      04h07      |             01h44            |
|   17   |   1,774,503   |     269,096    |      03h39      |             01h29            |
|   18   |   1,670,057   |     282,599    |      03h32      |             01h43            |
|   19   |   1,407,440   |     233,924    |      02h38      |             01h37            |
|   20   |    1365,479   |     221,790    |      02h26      |             01h04            |
|   21   |    888,502    |     134,649    |      00h05      |             00h02            |
|   22   |    895,732    |     140,667    |      00h05      |             00h02            |

All jobs are run using the same machine, `n2-standard-8`, only the attached data disk size changes.
This standard machine costs **0,388472 $US / 1 hour** (corresponding to the [rates](https://cloud.google.com/products/compute/pricing/general-purpose#n2-machine-types) as of October 2026).

## General information

the primary cost driver is typically the VM itself. Additional charges will apply for persistent disk storage, networking, logging, and other cloud services depending on the workflow. As a result, your calculation is best viewed as an approximation rather than an exact prediction of the final billed amount. Regarding your specific questions:

Compute charges generally begin when the cloud resources are provisioned and the virtual machine starts running, not when your analysis code begins doing useful work. This means time spent starting up the VM, pulling containers, staging files, and shutting down resources can contribute to costs. Charges are incurred as cloud resources are consumed, but there is typically a delay before they appear in billing reports. Billing information is not always reflected immediately after job completion. Depending on the service, costs may take several hours or longer to appear in reporting dashboards.

We can help you navigate and investigate the spend reports associated with your initial credits while still active. Once you have your own billing account attached to a billing pod, you can access much more detailed spending information through the Google Cloud Billing Console, including breakdowns by project, service, and SKU.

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
