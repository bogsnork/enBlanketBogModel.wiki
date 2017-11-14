
## Source Data

### Predictors
The predictors used in this model are as follows: 

#### CLIMATE DATA
All climate data was derived from *UKCP09: Met Office gridded land surface climate observations - long term averages at 5km resolution* (Met Office, 2017).  We have used the 1960 to 1990 long term averages (averages for more recent time periods are also available) on the assumption that blanket bog presence is most likely to correlate with historic climate than recent climatic changes.  However this needs to be tested against other ranges of available climate data and it other variables which determine extent of blanket bog.   

Full methodology and lots of further information is available from Met Office 2017, and in Perry et al, 2005.  The monthly long-term averages were aggregated to seasonal and annual data using the same methodology as the Met Office used for its 25km seasonal averages:  

>For the days of frost and days of rain variables the seasonal and annual averages are the total of the individual monthly averages. For the remaining variables the seasonal and annual averages are the mean of the monthly averages (allowing for differences in month length). To facilitate combining the baseline data with the UKCP09 climate projections, the 25 km baseline averages for rainfall have been expressed in units of millimetres per day (rather than total millimetres, as for the 5 km data sets).

Each season is comprised of three calendar months, as follows:  

* Winter = December, January, February  
* Spring = March, April, May  
* Summer = June, July, August  
* Autumn = September, October, November  

The following datasets are used as predictors in the model:  

|Dataset|Units|
|:----|:----|
|Growing degree days annual average|days|
|Growing season length annual average|days|
|Total rainfall annual average|mm|
|Mean daily rainfall annual average|mm|
|Days of rain above 10mm annual average|days|
|Days of rain above 1mm annual average|days|
|Mean annual maximum temperature|deg C|
|Mean annual temperature|deg C|
|Mean annual minimum temperature|deg C|

#### Topographic and hydrological data

TBC

### Training data
The model will be trained on `EXPLAIN TRAINING DATA` 

