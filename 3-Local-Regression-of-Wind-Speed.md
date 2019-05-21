# 2,  Local Regression of Wind Speed

The relationship between wind speed and wind power out is non-linear. We can divide the range of x variables (normalised wind speed in this case) into several spans, and choose the center of the span as the kernal. For example, we divide the whole range into 10 equal spans, which are [0, 0.1), [0.1, 0.2), [0.2, 0.3), etc. The center of the first span is 0.05, so the observations with wind speed smaller or larger than 0.05 will have a weaker effect on the final result. The longer the distance between 0.05, the effect is weaker. The effect is reflected in the weight matrix in the equations to perform least square minimization to find the optimal regression parameters.

The function to calculate the weight matrix can be gaussian function:
```R
calVecWeightLocalGaussian <- function(sigma, vecX, kernal, numTrain){
    vecWeight <- rep(NA, numTrain)
    for (i in 1:numTrain) {
        vecWeight[i] <- exp(-(vecX[i] - kernal)^2 / 2 / sigma^2)
    }
    return(vecWeight)
}
```

## 2.1,  Weighted Least Square Estimation

After finding the regression relationship for every kernal, we can get the value y (power output in this case) corresponding to the kernal. The line connecting the data points (kernal, kernalValue) is the regression line of the data.
```R
calKernalValue <- function(vecWeightKernal, kernal, numTrainClean, vecX = vecXClean, vecY = vecYClean){
    matWeightKernalDiag <- diag(vecWeightKernal, numTrainClean)
    matX <- matrix(1, nrow = numTrainClean, ncol = 2)
    matX[,2] <- vecX
    vecColY <- matrix(1, nrow = numTrainClean, ncol = 1)
    vecColY[,1] <- vecY
    vecBeta <- matrix(NA, nrow = 2, ncol = 1)
    vecBeta <- solve(t(matX) %*% matWeightKernalDiag %*% matX) %*% t(matX) %*% matWeightKernalDiag %*% vecColY
    cat("vecBeta = [", paste(vecBeta, collapse = ", "), "]\n", sep = "")
    ## Calculate value for the kernal
    vecColXKernal <- matrix(1, nrow = 2, ncol = 1)
    vecColXKernal[2, 1] <- kernal
    kernalValue <- (t(vecBeta) %*% vecColXKernal)[1]
    return(kernalValue)
}
```

## 2.2,  One Possible Model of Wind Speed

A local regression model can be visualized in the following graph.

![Local Regression of Wind Speed and Power Output](https://github.com/edxu96/WindPowerPrediction/blob/master/Image/103.png)

The spans between data points with nominal wind speed lower than 0.7 are shorter than those greater than 0.7. Short spans can model more sensitive relationship, while longer spans are more robust to bad-behaved data. The code in file `PreLocalReg.R` is:

```R
vecKernal <- rep(NA, 25)
vecKernal[1:21] <- seq(0, 0.7, by = 0.7 / 20)
vecKernal[21:25] <- seq(0.7, 1.2, by = 0.5 / 4)
```

```
vecKernal = [0, 0.035, 0.07, 0.105, 0.14, 0.175, 0.21, 0.245, 0.28, 0.315, 0.35, 0.385, 0.42, 0.455, 0.49, 0.525, 0.56, 0.595, 0.63, 0.665, 0.7, 0.825, 0.95, 1.075, 1.2]
```

## 2.3,  Prediction using Local Regression Model

The following function is used to predict the future wind power output using future ECMWF data as input.

```R
predLocalReg <- function(vecX, vecKernal, vecKernalValue){
    numPred <- length(vecX)
    vecPred <- rep(NA, numPred)
    for (i in 1:numPred) {
        x <- vecX[i]
        j <- 1
        while (!((vecKernal[j] <= x) & (vecKernal[(j + 1)] > x))) {
            j <- j + 1
        }
        x1 <- vecKernal[j]
        x2 <- vecKernal[(j + 1)]
        # print(x1)
        # print(x2)
        y1 <- vecKernalValue[j]
        y2 <- vecKernalValue[(j + 1)]
        vecPred[i] <- y1 + (x - x1) * (y2 - y1) / (x2 - x1)
    }
    return(vecPred)
}
```
