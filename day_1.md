# TAF products

1. Tables and/or plots in the `report` folder
2. SAG results submission
3. ASD forecast submission
4. FLR results object
5. Diagnostics: common and platform-specific
6. Text describing the results
7. Automation of tasks following the stock assessment

# Working environment

Originally, TAF was designed to contain only the final model. An open and
reproducible showcase of the assessment data and results, produced as a final
step after the assessment model has been finalized. Today, there is growing
interest in using TAF as:

- Environment to test different model configuration, repeatedly running the
  model with alternative data input and model settings

- Environment to compare and showcase more than one model, e.g., the current and
  previous assessment

# Overview

https://ices-eg.github.io/wg_WGTAFGOV/

*System*

- Architecture (core vision)
- 

*Readiness level*

0. Repo exists
1. Includes model.R
2. QC test meets the minimum criteria
3. Runs in a container
4. Assessment is published and linked to advice

# QC validation

*Package*

https://github.com/ices-tools-prod/qcTAF

*Dashboard*

https://github.com/ices-tools-prod/taf-qc-dashboard

*Validator*

https://github.com/ices-tools-prod/taf-qc-validator

# Advice sheet

*Advice*

Catches in the upcoming year should be no more than X tonnes.

*Plots*

Y, Rec, F, SSB

*Reference points*

MSY Btrigger, Fmsy, Blim, Bpa, Fpa

*Forecast*

Forecast table has rows representing scenarios: Fmsy, F=0, Fpa, SSB=Blim,
SSB=Bpa, F=Fcurrent. Columns include catch, Fbar, SSB.

# Assessment methods

```
SAM
SS3
SMS
Spict
A4a
Cat3
Cat5
Fsquared
Gadget
Workflow actions
```

# Template

Basic template can be a working TAF workflow that works for one particular
assessment, with documentation guiding a stock assessor (or agent) how to adapt
the template to their stock.

Smart template can have `if-else` blocks inside the scripts to make it easy (or
automatic) to apply the template to different stocks.

# Config

TAF template scripts should not contain numbers, such as catch in tonnes,
reference point values, or simulation settings. These numbers can be defined in
`config.R` or `settings.csv` inside the boot area.
