# Primary regional GMV baseline and longitudinal analyses (Tables S1 and S2)

In R, use these scripts: [Archer_IrritabilityVolume](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Archer_IrritabilityVolume.R) and [Archer_Long_IrritabilityVolume](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Archer_Long_IrritabilityVolume.R) to save residuals of covariates (age, sex, race/ethnicity, MRI model, parent education, medication use, total intracranial volume (ICV)) from brain volumes prior to running models in Mplus.

* Load data
* Create residuals from brain volumes for primary analysis using the covariates age, sex, race/ethnicity, MRI model, parent education, medication use, total intracranial volume (ICV)
* Save residuals and merge with original data
* Write as dat file to use in Mplus

In Mplus, use the following scripts:

* Use [Vol_1_Irr.inp](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Vol%201_Irr.inp) to run the baseline analyses for the 68 cortical regions and 19 cortical regions
* Use [Vol_1_Irr_long.inp](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Vol_1_Irr_long.inp) to run the longitudinal analyses for the 68 cortical regions and 19 subcortical regions

The two scripts above are examples of the 87 scripts used to analyze associations between regional gray matter volumes (GMV) and the irritability factor controlling for the primary covariates (age, sex, race/ethnicity, MRI model), as well as parent education, medication use, and total intracranial volume (ICV) at baseline and at first-year follow-up. Details below.

* Load the subject data from the .dat file
* Specifies variable names in the .dat file in the correct order
* Specifies which variables will be used in the analyses
* Specifies which variables are categorical
* Specifies notation for missing variables
* Applies post-stratification weights to account for the stratification of the sample in data collection sites
* Specifies ID variable
* Accounts for clustering within families
* Standardizes the brain volume variable
* Specifies the analysis estimator, iterations, and type
* Runs SEM models for individual brain volume according to the following formula: regional GMV = age + sex + race/ethnicity + MRI model + irritability

# Sensitivity regional GMV analyses (Table S4)

In R, use this script: [Archer_Irritability_Sensitivity](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Archer_Irritability_Sensitivity.R) to save residuals of covariates (age, sex, race/ethnicity, MRI model, parent education, medication use, scanner motion) from brain volumes prior to running models in Mplus.

* Load data
* Create residuals from brain volumes for primary analysis using the covariates age, sex, race/ethnicity, MRI model, parent education, medication use, scanner motion
* Save residuals and merge with original data
* Write as dat file to use in Mplus

In Mplus, use the same script as above to run the motion sensitivity analyses for the cortical and subcortical regions.

This script analyzes associations between regional GMVs and the irritability factor controlling for the primary covariates (age, sex, race/ethnicity, MRI model, parent education, medication use, ICV), just as the primary script above. However, this script also controls for the corresponding additional sensitivity covariate (scanner motion).

# Sex differences regional GMV analyses (Table S5)

In R, use this script: [Archer_Irr_Vol_sexdiff](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Archer_Irr_Vol_sexdiff.R)to create interaction variable of brain volume and sex prior to running models in Mplus.

* Load data
* Center variables
* Create interaction variable of significant brain volume region and sex 
* Write as dat file to use in Mplus

In Mplus, use the following script:

* Use [Vol_7_Irr_sexdiff.inp](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Vol_7_Irr_sexdiff.inp) to run the analyses examining sex differences with the significant cortical regions

The script above analyzes sex differences within the significant cortical regions as defined in Table S1.

# Primary regional CT analyses (Tables S3)

In R, use this script: [Archer_IrritabilityCT](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Archer_IrritabilityCT.R) to save residuals of covariates (age, sex, race/ethnicity, MRI model, parent education, medication use, total intracranial volume (ICV)) from cortical regions prior to running models in Mplus.

* Load data
* Create residuals from cortical regions for primary analysis using the covariates age, sex, race/ethnicity, MRI model, parent education, medication use, total intracranial volume (ICV)
* Save residuals and merge with original data
* Write as dat file to use in Mplus

In Mplus, use the following script: 

* Use [CT_Irr_1](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/CT_1_Irr.inp) to run the baseline analyses for the 68 cortical regions

The script above is an example of the 68 scripts used to analyze associations between regional cortical thickness and the irritability factor controlling for the primary covariates (age, sex, race/ethnicity, MRI model), as well as parent education, medication use, and total intracranial volume (ICV) at baseline. Details below.

* Load the subject data from the .dat file
* Specifies variable names in the .dat file in the correct order
* Specifies which variables will be used in the analyses
* Specifies which variables are categorical
* Specifies notation for missing variables
* Applies post-stratification weights to account for the stratification of the sample in data collection sites
* Specifies ID variable
* Accounts for clustering within families
* Standardizes the brain cortical thickness variable
* Specifies the analysis estimator, iterations, and type
* Runs SEM models for indiviudal cortical thickness according to the following formula: regional CT = age + sex + race/ethnicity + MRI model + irritability

# Demographics (Table 1)

In R, use this script: [Demo_Irritability.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Demo_Irritability.R) to obtain the demographics for the final sample included in the primary analyses (N = 10,647).

* Load data from the .dat file and append column names
* Find mean and SD of sample age
* Find number and percentage of each sex
* Find number and percentage of each race/ethnicity category
* Find number and percentage of each income category
* Find number and percentage of each parental education category

# Scatterplot (Figure 3B)

In Mplus, use this script: [Irr_Factor.inp](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Irr_Factor.inp) to extract factor scores for the irritability factor for each participant to use for a scatterplot.

* Replicate the prior Mplus scripts, but run the latent model only without any brain volume regressions included

* Add these lines at the end of the Mplus script in order to export the factor scores in a .dat file

`savedata: FILE IS Irr_factor.dat; SAVE=FSCORES;`

In R, use this script [Scatterplot.R](https://github.com/VU-BRAINS-lab/Archer_Irritability_Brain/blob/main/Scatterplot.R) to create a scatterplot plotting a significant region's cortical GMV (Volume 57) and irritability factor scores.

* Load data from the .dat file with the extracted factor scores and add column names (names of variables in the .dat file are listed in the Mplus output file in order)
* Delete all data from that .dat file but for the subject IDs and the factor scores
* Load the original dat file with all data in it
* Merge the two dat files
* Create a vector with all 68 cortical regions
* Create a sum variable for all 68 cortical regions for each participant and convert from cubic mm to cubic cm
* Create grouped variables for MRI model and race covariates
* Define the covariates as factors (sex, race/ethnicity, MRI model) or as numeric (irritability, age)
* Run model
* Convert the fitted object to the gamViz class to use the tools in mgcViz
* Create scatterplot for irritability factor with specific formatting and save as png file

# Brain Figure (Figure 3A)
See how to create the Brain Figure [here](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/wiki/Brain-Figures).
