# cms-egm-hlt-validation
Scripts used for CMS EGamma HLT FullSim valdb validation to produce organized comparison plots.

# Usage
These scripts run on DQMIO files from:
https://cmsweb.cern.ch/dqm/relval/data/browse/ROOT/RelVal/
Get the versions that are being targeted/referenced by the campaign description, for EGamma we use RelValZEE samples. The GT is specified in the campaign description.

Run the script:
```
python pyScripts/makeDQMHLTRelValPlots.py <target>.root <reference>.root -o results
```
The labels on the plots are inferred from the file names, but sometimes there are special campaigns that compare samples that are very similars and the file names do not reflect that. For that there are the optional ```-l1 label1``` and ```-l2 label2``` flags that allow you to give additional info to the labels to identify what is what.

