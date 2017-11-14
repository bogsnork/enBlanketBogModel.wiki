Welcome to the enBlanketBogModel wiki!

---
title: "England Blanket Bog Model ReadMe"
author: "CK"
date: "6 October 2017"
output: html_document
---

## About
We are developing a model which can predict the presence of blanket bog where it is found in England.    

## Progress
A number of random forest models have been fitted for Cumbria, and one model has been chosen to predict blanket bog in Cumbria. 

###Model details: 

####Main branch

This is initially based on Cumbria

M.rf.3.final
Random Forest 

1106 samples
  15 predictor
   2 classes: 'absent', 'present' 

No pre-processing
Resampling: Bootstrapped (25 reps) 
Summary of sample sizes: 1106, 1106, 1106, 1106, 1106, 1106, ... 
Resampling results across tuning parameters:

  mtry  Accuracy   Kappa    
   2    0.9349493  0.8686078
   8    0.9341944  0.8671090
  15    0.9301934  0.8589484

Accuracy was used to select the optimal model using the largest value.
The final value used for the model was mtry = 2.

Coefficients:
"elev"          "aspect"        "slope"         "outflow"       "inflow"       
"surf"          "gdd"           "gsl"           "rain_ann"      "rain_daily"   
"raindays_10mm" "raindays_1mm"  "temp_mean"     "temp_min"      "temp_max"   

See notebook/bb_run_models.3.nb.html for more info. 

**need to update this up to model 7a**

####Yorkshire Dales Pilot branch

Following Model 7a, trying the approach out on a different area: Yorkshire Dales and Nidderdale.  Main lessons from Model 7a: 

* general approach OK
* output should be probability of blanket bog potential   
*	moorland line operates very differently in some areas (e.g. it’s actually in the valleys in the Derbyshire Dales) and it reflects land management intervention, which we are (sort of by definition) trying to see beyond.  So needs a rethink.  
*	How does it relate to the National Soils Map (the Cranfield one)  
* age of the climate data I’ve been using (period 1960 to 1990): still makes sense to train the model on the historic data, because its more closely reflects the conditions the bog developed.  However for predicting potential we can use most recent climate data (early 2000s), and climate projections, see below. *	develop scenarios for blanket bog potential under different climate projections  




## References

Met Office (2017): UKCP09: Met Office gridded land surface climate observations - long term averages at 5km resolution. Centre for Environmental Data Analysis, accessed on 01/10/2017. http://catalogue.ceda.ac.uk/uuid/620f6ed379d543098be1126769111007

Perry, Matthew, and Daniel Hollis. "The generation of monthly gridded datasets for a range of climatic variables over the United Kingdom." International Journal of Climatology 25.8 (2005): 1041-1054. https://www.metoffice.gov.uk/binaries/content/assets/mohippo/pdf/p/8/monthly_gridded_datasets_uk.pdf

R Core Team (2016). "R: A language and environment for statistical computing. R Foundation for Statistical Computing"", Vienna, Austria. URL http://www.R-project.org/.
