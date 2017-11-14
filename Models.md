## Models
*explain what models are used, what models were tried and rationale for choice.* 

## Project information
This project was carried out in `R` (R Core Team, 2016) and is a mixture of `R script` (`.R`) and `Rmarkdown  Notebook` (`.rmd`).  The code in this repository is intended to be run in the order below.  However any data output from one script that is to be passed forward to a later script has been saved with `save()` either as  `.rda` file or as a raster stack into a `.tiff` file.  The later script then loads the files.  This is particularly useful for the `.Rmd` files which can all be independently 'knitted'.  Currently, no scripts are 'sourced' into another script.  

|Script filename|Type|Purpose|
|:--------------|:---|:---------------------------------------------|
|ukcp09DataImport.R|R script|imports climate data as `ESRI ASCII` files, converts to raster and calculates seasonal and annual averages|
|bb_data_prep.Rmd|Rmarkdown|data preparation. Imports topo and hydro `.tiff` files and converts to raster, calculates slope and aspect rasters, resamples climate rasters|
|bb_input_data.Rmd|Rmarkdown|Creates input dataset for models by extracting location info from peat depth file and extracting predictor variables from rasters|
|bb_model_selection.Rmd|Rmarkdown|Runs a number of models and assesses performance|
|bb_model_run.Rmd|Rmarkdown|Runs final model and creates final outputs|
|bb_predict.Rmd|Rmarkdown|Uses model to predict blanket bog with a raster stack of predictors|
