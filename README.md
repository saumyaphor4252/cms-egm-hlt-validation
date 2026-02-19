# cms-egm-hlt-validation
Scripts used for CMS EGamma HLT Release Validations to produce organized comparison plots.

# CMSSW set-up
```
cmsrel CMSSW_16_0_0_pre4; cd CMSSW_16_0_0_pre4; cmsenv
```

# Usage
These scripts run on DQMIO files from:
https://cmsweb.cern.ch/dqm/relval/data/browse/ROOT/RelVal/
Copy the files needed for Target and Referenc by the campaign description; for EGamma we use RelValZEE samples. The GT is specified in the campaign description.

Run the script:
```
python3 pyScripts/makeDQMHLTRelValPlots.py <target>.root <reference>.root -o results
Eg. python3 pyScripts/makeDQMHLTRelValPlots.py DQM_V0001_R000000001__RelValZEE_14__CMSSW_16_0_0_pre4-PU_151X_mcRun3_2025_realistic_v4_STD_2025_PU-v2__DQMIO.root DQM_V0001_R000000001__RelValZEE_14__CMSSW_16_0_0_pre3-PU_151X_mcRun3_2025_realistic_v4_STD_2025_PU-v1__DQMIO.root -o results 
```
The labels on the plots are inferred from the file names, but sometimes there are special campaigns that compare samples that are very similars and the file names do not reflect that. For that there are the optional ```-l1 label1``` and ```-l2 label2``` flags that allow you to give additional info to the labels to identify what is what.

