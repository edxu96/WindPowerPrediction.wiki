
Wind Power Prediction with ECMWF Data as Input using Statistical Learning

# 1.1,  Introduction

Because of many non-linear factors, the modelling of relationship between wind power output of a wind farm and ECMWF data is difficult. Based on the relationship, we can predict the wind power output using ECMWF forecast of the future wind as input. Then, the prediction can be used in the trading in electricity market. With more and more penetration of wind power in electricity production, the modelling and prediction becomes more and more essential. Regression and tree-based statistical learning methods are used in this project, which are both powerful and easy to interpret.

There are three kinds independent variables: wind speed, wind direction and time. Both the wind speed and wind direction are non-linear. Firstly, we use local regression to construct models using different weight matrix in weighted least square estimation. The weight matrix reflects the effect of different observations. According to the cross-validation result, we select the best adaptive strategy (seasonal adaptive in this case). Then, we optimize the concentration coefficients for wind direction using cross-validation. Finally, we use all the parameters to predict.

# 1.2,  Parameters in the Calculation Process

There are some control parameters in the `main.R` file:

```R
## 0.1,  Control Parameters 1
numFold      <- 10   # [number of folds for cross validation]
numIte       <- 1    # [number of further iterations]
outputSeries <- 6    # [series number of the output file]
wheOutput    <- T    # [whether to output the results]
wheVali      <- F    # [whether to validate the result]
numConCoef   <- 360  # [number of concentration coefficients]
## 0.2, Name of the data files
strNameTrain <- "Data/TrainData4.csv"
strNamePred  <- "Data/WeatherForecastInput4.csv"
strNameVali  <- "Data/TrainData4.csv"  # Data for validation is the tail data in training data in next session
## 0.4,  Control Parameters 2
deltaKernalSeasonPred <- numPred / 2  # will set the center of prediction period as the main season.
```
