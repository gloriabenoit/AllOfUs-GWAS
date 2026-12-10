# Binary phenotypes

Not much changes when running a GWAS on a binary phenotype compared to a quantitative one:

* Phenotype values must be coded with **1** for controls and **2** for cases
* The `qt-residualize` modifier is replaced by `cc-residualize`
* Execution time is much longer
* PLINK output files end with `.glm.logistic.hybrid` (and not `.glm.linear`)

The main hurdle is the definition of the cases and the controls, knowing what fields to use, what thresholds, etc.
