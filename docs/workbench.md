# Understanding the workbench

If this is your first time using the All of Us Researcher Workbench, or if you are unsure about how some things work, please read this page. However, it is obviously not mandatory to complete the tutorial.

For more detailed information, you can check the [User Support Hub](https://support.researchallofus.org/hc/en-us) for a [quickstart](https://support.researchallofus.org/hc/en-us/articles/41981050556564-Researcher-Workbench-Getting-Started-Guide) or a tutorial on the [Data Explorer](https://support.researchallofus.org/hc/en-us/articles/41981213271188-Data-Explorer-in-Researcher-Workbench).

## Workspace

!!! info
    To set up your first workspace, please check the [official documentation on the matter](https://support.researchallofus.org/hc/en-us/articles/41981050556564-Researcher-Workbench-Getting-Started-Guide).

Your workspace is your main access to the All of Us data. It includes four tabs:

* The ***Overview*** tab includes an editable version of the workspace description provided during the workspace creation process
* The ***Resources*** tab houses the data resources for facilitating analysis
* The ***Apps*** tab includes the cloud computing resources such as JupyterLab, R Analysis Environment, Visual Studio Code, etc.
* The ***Workflows*** tab is where you can add, run, and monitor workflows after they have been added to the workspace

You will be mainly using the *Resources* and *Apps* tabs.

!!! warning
    You can't change the pod (billing) of a workspace once it's selected. If you want to change it, you need to duplicate the workspace.

## Resources

### Cohort builder

To run analysis on a specific set of AoU participants, you need to create a cohort.
Cohorts are dynamic objects that evolve with any update to the data.

To capture data at a specific point in time, you need to do a Data Snapshot. It will save your
However, to access its data you need to do a Data Snapshot which captures data at that point in time.

### Buckets

Buckets are used to store, organize, and control access to file data in cloud storage services.
You can view it as a shared folder, where files can be accessed from your computer or virtual machines (VM) in the cloud.
Each bucket has a globally unique name, and a storage region that’s specified on creation.

!!! tip
    We recommend having one bucket per side project inside of your workspace, to keep things tidy.

Buckets can be browsed directly from the workspace's page.
However, you can only view notebooks. To open any other type of files, you need to launch an app.

## Apps

A cloud app is a configurable pool of cloud computing resources. Cloud apps consist of a virtual machine and a persistent disk, with some useful libraries and tools preinstalled.
They are your main way of interacting with AoU data.

Apps take 5 to 15 minutes to start up and can be "turned off" two ways:

* **Stopping** an app means putting it on stand by, reducing its costs greatly. This is particularly useful when you don't want to loose the context of your analysis as a stopped app can be restarted.
* **Deleting** an app means removing it entirely. It is useful when your analysis is done, to avoid paying for extra resources.

!!! tip
    If the context of your app does not matter, we recommend deleting it rather than stopping since the time needed to restart will be the same.

## Workflows

In the Researcher Workbench, multiple workflow engines are available:

* [dsub](https://github.com/DataBiosphere/dsub/tree/main)
* [Cromwell](https://cromwell.readthedocs.io/en/stable/)
* [Nextflow](https://docs.seqera.io/nextflow)

!!! info
    You can find more information on workflow engines in the workbench in the [official documentation on the matter](https://support.workbench.verily.com/docs/guides/workflows/workflows/).

These engines allow for parallelization of jobs across multiple virtual machines and will automatically stop once execution is completed.

Most need to be launched from an app, but Cromwell jobs can actually be viewed from the *Workflow* tab of your workspace.

## Egress alerts

Sometimes, running apps can be stopped because of a potential data egress from your workspace. This alert allows AoU to monitor any potential policies violiating behavior.
However, it can sometimes happen when working with large sized data (i.e.: genomics) or large sized notebooks.

In any case, when triggered you will receive an email alerting you of your suspension and asking you to fill a form about the incident.
After completion, it takes about 24h for your account to be reinstated, but you can still work with apps.
Therefore, you can simply restart your app and continue your work.

!!! warning
    This is assuming you have not done anything wrong, and the alert was triggered because of big data/notebooks.
    We cannot assure account reinstatement if policies were truly violated.
