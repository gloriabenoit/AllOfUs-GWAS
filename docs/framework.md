# Common framework

There are a number of files that can be reused across GWAS or other analysis.

## Environnement variables

To easily access key workspace-level variables, like the Google Cloud project, workspace buckets, and CDR, you can save the following code in a script named `set_my_env.sh`:

```bash title="set_my_env.sh"
#!/bin/bash

username="Your username"

export bucket=`wb resolve --id gwas_tutorial`
export WORKSPACE_BUCKET_URL=`wb resource resolve --id gwas_tutorial`
echo "WORKSPACE_BUCKET_URL"=$WORKSPACE_BUCKET_URL

echo "GOOGLE_CLOUD_PROJECT="$GOOGLE_CLOUD_PROJECT
echo "GOOGLE_PROJECT="$GOOGLE_PROJECT

echo "WORKBENCH_USER_EMAIL"=$WORKBENCH_USER_EMAIL

export WORKSPACE_CDR=`wb resolve --id C2025Q4R6`
echo "WORKSPACE_CDR="$WORKSPACE_CDR

export WORKSPACE_BUCKET=$WORKSPACE_BUCKET_URL
echo "WORKSPACE_BUCKET="$WORKSPACE_BUCKET

export DSUB_USER_NAME=$username
echo "DSUB_USER_NAME="$DSUB_USER_NAME

export DATASET_URL=`wb resolve --id vwb-aou-datasets-controlled-v9`
echo "DATASET_URL="$DATASET_URL
```

!!! warning
    Don't forget to set `username` with your AoU username.

## Using dsub

We will use [dsub](https://github.com/DataBiosphere/dsub) to make it easy to submit and run batch scripts in the cloud.
With this, we will launch 22 jobs (one per chromosome) to parallelize the GWAS.

!!! info
    For more information, please check the [official documentation on the matter](https://support.researchallofus.org/hc/en-us/articles/4692986669332-Use-dsub-in-the-All-of-Us-Researcher-Workbench).

To run, dsub needs a docker image.
However, the [docker image](https://hub.docker.com/r/biocontainer/plink2) suggested for running PLINK2 is outdated (Jan 2020).
Therefore, we are using our [own docker image](https://hub.docker.com/r/vlegrand/plink_aof_ggs) (version *5*) with a more recent version (Apr 2025).

To run dsub more easily, you can save the following function in a script named `aou_dsub.sh`:

```bash title="aou_dsub.sh"
function aou_dsub () {

  # Get a shorter username to leave more characters for the job name.
  local DSUB_USER_NAME="$(echo "${OWNER_EMAIL}" | cut -d@ -f1 | tr '.' '-' | tr -d '\r')"
  
  dsub \
      --provider google-batch \
      --user-project "${GOOGLE_PROJECT}" \
      --project "${GOOGLE_PROJECT}" \
      --network "global/networks/network" \
      --subnetwork "regions/us-central1/subnetworks/subnetwork" \
      --service-account "$(gcloud config get-value account)" \
      --use-private-address \
      --regions us-central1 \
      --user "${DSUB_USER_NAME}" \
      --image "${ARTIFACT_REGISTRY_DOCKER_REPO}/vlegrand/plink_aof_ggs:5" \
      --logging "${WORKSPACE_BUCKET}/dsub/logs/{job-name}/{user-id}/$(date +'%Y%m%d/%H%M%S')/{job-id}-{task-id}-{task-attempt}.log" \
      "$@"
}
```

!!! note
    The Docker image used here contains only PLINK2. However you can choose whichever image you'd like to run your analysis.
    Just make sure that the plink version has the parameters you wish to use.

This wrapper allows us to run dsub without having to retype the same parameters everytime.
Now you can simply run the command `aou_dsub` with any additionnal parameter.

!!! warning
    Please make sure to use a version of dsub equal or newer than `0.5.5`.
    You can check the current version with `dsub --version` and upgrade it with `pip install --upgrade dsub`.
