Cohorts created in YAIB are built to be easily adaptable. For example, predicting ordinal KDIGO
stage rather than binary presence/absence of AKI is as simple as changing the outcome variable
from aki to kdigo. More substantial changes to the task are also supported. If the general setup
(i.e., covariates, exclusion criteria, etc.the outcome should be created as a clinical concept in ricu which can then simply be used as
the outcome variable. If covariates, exclusion criteria, or prediction times change, existing helper
functions can be utilized. See the existing task definitions for further examples) remains the same but a novel outcome should be predicted,