# Building cohorts

Although it is possible to select our phenotype with a script using [SQL queries](https://support.researchallofus.org/hc/en-us/articles/360039585491-Exploring-Concepts-with-OMOP-and-SQL), we find it easier through the [Data Explorer](https://support.workbench.verily.com/docs/guides/data_explorer/workbench_data_explorer/).

Every cohort starts as a blank slate containing all AoU participants.
You can then add filters based on different fields to select of specific set of individuals.

For this tutorial, we will build two cohorts:

* A *general* cohort, containing all participants
* A *specific* cohort, containing participants with BMI information

!!! tip
    The general cohort is meant to be reused. You don't need to rebuild it for every analysis.

## General cohort of all participants

In the ***Resources*** tab, click on "*+ New resource*" then "*New cohort*" and select the following configuration:

1. **Select collection**: All of Us Controlled Tier
2. **No new policies**
3. **Enter cohort details**:
    * **Cohort name (Required)**: All participants
    * **Description**: Every participants in AoU.
    * **Create a new folder**:
        * **Folder name (Required)**: Cohorts
        * **Folder path (Required)**: *Root of your workspace*
        * **Description**: Folder containing AoU cohorts.

Once created, the Data Explorer should open, allowing you to view some basic statistics about your cohort.
In the top left corner, you should see **747,029 participants**.

!!! info
    You can find a more detailed guide on cohort creation in the [official documentation](https://support.workbench.verily.com/docs/guides/data_explorer/data_explorer_quickstart/#step-by-step-guide)

## BMI-specific cohort

For the sake of this tutorial, we want to select the AoU participants with BMI data.
You can build the cohort same ways as before, with some tweaks to the configuration:

1. **Select collection**: All of Us Controlled Tier
2. **No new policies**
3. **Enter cohort details**:
    * **Cohort name (Required)**: BMI
    * **Description**: Participants with Body Mass Index (BMI) measurements
    * **Add to an existing folder**:
        * **Folder path (Required)**: Cohorts

In the Data Explorer, we will add a new criteria for group 1 by clicking on "*Add some criteria*".
Then under *Physical Measurements*, we will select "***+ BMI***" before clicking on "*Apply*" in the bottom right corner of the left panel.
You should get a total size of **574,677 participants**.

!!! tip
    Don't forget to click on "*Apply*" to update your cohort.
