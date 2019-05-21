# 2 Validation and Evaluation

## 2.1,  Root-Mean-Square Error

The root-mean-square error (rmse) can be used for the indication of prediction accuracy, which can be calculated by the following function.
```R
calPredictionRMSE <- function(vecPred, vecValid){
    rmse <- sqrt(sum((vecValid - vecPred)^2, na.rm = TRUE) / length(vecPred)) * 100
    return(rmse)
}
```

## 2.2,  Cross Validation

To pass the models for every fold, `vecKernal` and `listVecKernalValue` are all the data needed, and the function `predLocalReg` is needed.

```R
crossValid <- function(dat, vecKernal, listVecKernalValue, numFold = 10){
    vecSquaredError <- rep(NA, numFold)
    for (i in 1:numFold) {
        datForTest <- dat[(dat$index == i),]
        vecPowerPred <- predLocalReg(datForTest$speed.center, vecKernal, listVecKernalValue[[i]])
        vecSquaredError[i] <- sum((datForTest$power - vecPowerPred)^2, na.rm = TRUE)  # [squared (prediction) error]
    }
    meanSquaredError <- sum(vecSquaredError) / numFold  # [mean squared (prediction) error]
    return(meanSquaredError)
}
```

## 2.3,  Residual Analysis

### Sign Test
