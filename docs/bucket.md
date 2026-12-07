# Creating buckets

To keep your project tidy, we can create a new [storage bucket](https://support.workbench.verily.com/docs/guides/research_data/data_resource_operations/#storage-buckets), where we will be storing all the results of this tutorial.

In the ***Resources*** tab, click on "*+ New resource*" then "*New Cloud Storage bucket*" and select the following configuration:

* **Resource ID (Required)**: gwas_tutorial
* **Folder path (Required)**: *Root of your workspace*
* **Description**: Tutorial bucket to perform a GWAS in.
* **Bucket name (Required)**: *Automatically generated name*

Inside of our bucket, we will use the following structure.

```text
├── data
│   ├── processed
│   └── raw
├── res
└── src
    ├── commands
    └── tasks
```

You can recreate it once inside an app with the following commands:

```bash title="In a terminal"
path="/home/jupyter/workspace/gwas_tutorial"
mkdir -p $path/data/raw $path/data/processed $path/res $path/src/commands $path/src/tasks
```
