Dataset info paper:

* It predicts whether the patient is readmitted within 30 days (or not) - binary classification
* Uses Logistic Regression
* Doesn't use `weight`, or `payer code`, but adds a new `missing` class for missing values in `medical specialty`
* If the same patient occurs more than once, only the first time was considered (Logistic Regression requires the samples to be independent?)
* "Additionally, we removed all encounters that resulted in either discharge to a hospice or patient death, to avoid biasing our analysis." 
* "Additionally, we removed all encounters that resulted in either discharge to a hospice or patient death, to avoid biasing our analysis."
* Main thing is whether the HbA1c test was admissioned - if so, the readmission was reduced
* sex was not found important
* **To summarise**: More biological than the Medium posts. Maybe I should look at the paper again after playing with the data, as I will understand more.

Kaggle:

* Analyse factors related to readmission regarding patients with diabetes
* It is important to know if a patient will be readmitted in some hospital. The reason is that you can change the treatment, in order to avoid a readmission.

Medium article 1:

* "Hospital Readmission Reduction Program ([HRRP](https://www.cms.gov/Medicare/Quality-Initiatives-Patient-Assessment-Instruments/Value-Based-Programs/HRRP/Hospital-Readmission-Reduction-Program.html)), which reduces reimbursement to hospitals with above average readmissions"
* "If we look at the IDs_mapping.csv provided by UCI we can see that 11,13,14,19,20,21 are related to death or hospice. We should remove these samples from the predictive model since they cannot be readmitted"
* "diag1, diag2, diag3 — are categorical and have a lot of values. We will not use these as part of this project, but you could group these ICD codes to reduce the dimension. We will use number_diagnoses to capture some of this information." - dimensionality reduction? it looks a bit tricky tho
* **To summarise:** an in-depth research which is exactly what is expected from me 

Medium article 2:

* Uses logs
* Many other stuff but am lazy to look into now



**Could use both articles + do my stuff**



Resources:

* [Dataset and info paper](http://archive.ics.uci.edu/ml/datasets/Diabetes+130-US+hospitals+for+years+1999-2008)

* [Kaggle](https://www.kaggle.com/brandao/diabetes)
* [Medium article by Long](https://towardsdatascience.com/predicting-hospital-readmission-for-patients-with-diabetes-using-scikit-learn-a2e359b15f0)
* [Medium articles (2) by Raza](https://medium.com/berkeleyischool/how-to-use-machine-learning-to-predict-hospital-readmissions-part-1-bd137cbdba07)