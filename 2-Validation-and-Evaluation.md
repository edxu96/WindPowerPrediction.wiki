
# 2.1,  Root-Mean-Square Error

The root-mean-square error (`rmse` or `rootMeanSquaredError`) can be used for the indication of prediction accuracy, which can be calculated by the following function. This method will be used both in cross-validation and prediction validation.

```R
calPredictionRMSE <- function(vecPred, vecValid){
    lengthNoNa <- sum(!is.na(vecPred), na.rm = T)  # Because we don't count the NA value in the following calculation,
    # the length of the vecPred must minus the NA prediction. Usually, there is no NA in prediction.
    rmse <- sqrt(sum((vecValid - vecPred)^2, na.rm = TRUE) / lengthNoNa) * 100  # % must be used
    return(rmse)
}
```

# 2.2,  Cross Validation

To pass the models for every fold, `vecKernal` and `listVecKernalValue` are all the data needed, and the function `predLocalReg` is needed.

```R
crossValid <- function(vecKernal, listVecKernalValue, datf = datfTrain, numFold = 10){
    vecRootMeanSquaredError <- rep(NA, numFold)
    for (i in 1:numFold) {
        datForTest <- datf[(datf$index == i),]
        vecPowerPred <- predLocalReg(datForTest$speed.center, vecKernal, listVecKernalValue[[i]])
        vecRootMeanSquaredError[i] <- calPredictionRMSE(vecPowerPred, datForTest$power)
    }
    aveRootMeanSquaredError <- sum(vecRootMeanSquaredError) / numFold  # [mean of mse]
    return(aveRootMeanSquaredError)
}
```

Every validation in cross-validation follows a root-mean-squared error. The objective value in optimization using cross-validation is the average value of all the rmse, which is `aveRootMeanSquaredError`.

```R
aveRootMeanSquaredError <- sum(vecRootMeanSquaredError) / numFold  # [mean of mse]
```

The average value `aveARMSE` of `aveRootMeanSquaredError` shows the overall effect of all concentration coefficients.

```R
aveARMSE = <- sqrt(sum((vecObj - mseBenchmark)^2) / numConCoef) * 100  # %
```

# 2.3,  Models for Cross-Validation

The `kernalSeason` is the center of the validation period. Besides, the weight for the data in validation period is set to 0, because the effect of those data shouldn't be considered in the cross-validation.

```R
for (i in 1:numFold) {
    minSeriesVali <- min(datfTrain[(datfTrain$index == i),]$series)  # [beginning of the validation period]
    maxSeriesVali <- max(datfTrain[(datfTrain$index == i),]$series)  # [end of the validation period]
    vecKernalSeason[i] <- (minSeriesVali + maxSeriesVali) / 2  # Set the center time of validation period as the kernal
    listMatWeightSeason[[i]] <- calMatWeightSeasonGaussian(matWeight, datfTrain$series, vecKernalSeason[i])
    listMatWeightSeason[[i]][minSeriesVali:maxSeriesVali,] <- 0  # Set the weight for the data in validation period to
    # 0, because the effect of those data cann't be considered in the cross-validation.
}
```

<!---
## 2.3,  Residual Analysis

### Sign Test

--->
