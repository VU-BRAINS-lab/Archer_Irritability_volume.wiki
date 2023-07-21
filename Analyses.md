# Primary regional GMV baseline and longitudinal analyses (Tables S1 and S2)
In Mplus, use the following scripts:

* Use ____ to run the baseline analyses for the 68 cortical regions and 19 cortical regions
* Use ____ to run the longitudinal analyses for the 68 cortical regions and 19 subcortical regions

The two scripts above are examples of the 87 scripts used to analyze associations between regional gray matter volumes (GMV) and the irritability factor controlling for the primary covariates (age, sex, race/ethnicity, MRI model) at baseline and at first-year follow-up. Details below.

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

## Sensitivity regional GMV analyses (Tables S4 and S5)
In Mplus, use the following scripts:

Use [LD_BifactorVol_Desikan_ICVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_ICVSensitivity.inp) to run the intracranial volume (ICV) sensitivity analyses for the cortical regions
Use [LD_BifactorVol_Desikan_GMVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_GMVSensitivity.inp) to run the total GMV sensitivity analyses for the cortical regions
Use [LD_BifactorVol_Desikan_IncomeParentalEduSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Desikan_IncomeParentalEduSensitivity.inp) to run the income and parental education sensitivity analyses for the cortical regions
Use [LD_BifactorVol_Subcortical_ICVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_ICVSensitivity.inp) to run the ICV sensitivity analyses for the subcortical regions
Use [LD_BifactorVol_Subcortical_GMVSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_GMVSensitivity.inp) to run the total GMV sensitivity analyses for the subcortical regions
Use [LD_BifactorVol_Subcortical_IncomeParentalEduSensitivity.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Subcortical_IncomeParentalEduSensitivity.inp) to run the income and parental education sensitivity analyses for the subcortical regions
All of the scripts above analyze associations between regional GMVs and the psychopathology factors from the bifactor model (general psychopathology, specific conduct problems, specific internalizing, and specific ADHD) controlling for the primary covariates (age, sex, race/ethnicity, MRI model), just as the primary scripts above. However, these scripts also control for the corresponding additional sensitivity covariates (ICV, total GMV, income and parental education).

### Demographics (Table 1)
In R, use this script: [LD_BifactorVol_Demographics.R](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_Demographics.R) to obtain the demographics for the final sample included in the primary analyses (N = 9,608).

Load data from the .dat file and append column names
Find mean and SD of sample age
Find number and percentage of each sex
Find number and percentage of each race/ethnicity category
Find number and percentage of each income category
Find number and percentage of each parental education category

#### Scatterplot (Figure 3B)
In Mplus, use this script: [LD_BifactorVol_BifactorScores.inp](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_BifactorScores.inp) to extract factor scores for each psychopathology factor for each participant to use for scatterplots.

Replicate the prior Mplus scripts, but run the bifactor model only without any brain volume regressions included

Add these lines at the end of the Mplus script in order to export the factor scores in a .dat file

savedata: FILE IS Bifactor.dat; SAVE=FSCORES;

In R, use this script [LD_BifactorVol_CorticalScatterPlots.R](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/blob/master/LD_BifactorVol_CorticalScatterPlots.R) to create scatterplots plotting the total cortical GMV and bifactor scores for each factor.

Load data from the .dat file with the extracted factor scores and add column names (names of variables in the .dat file are listed in the Mplus output file in order)
Delete all data from that .dat file but for the subject IDs and the factor scores
Load the original dat file with all data in it
Merge the two dat files
Create a vector with all 68 cortical regions
Create a sum variable for all 68 cortical regions for each participant and convert from cubic mm to cubic cm
Create grouped variables for MRI model and race covariates
Define the covariates as factors (sex, race/ethnicity, MRI model) or as numeric (psychopathology factors, age)
Run model
Convert the fitted object to the gamViz class to use the tools in mgcViz
Create scatterplots for each factor separately with specific formatting and save as png files

##### Brain Figure (Figure 3A)
See Brain Figures [here](https://github.com/VU-BRAINS-lab/Durham_bifactor_volume/wiki/Brain-Figures)
Footer