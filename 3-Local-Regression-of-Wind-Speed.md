
The relationship between wind speed and wind power out is non-linear. We can divide the range of x variables (normalised wind speed in this case) into several spans, and choose the center of the span as the kernal. For example, we divide the whole range into 10 equal spans, which are [0, 0.1), [0.1, 0.2), [0.2, 0.3), etc. The center of the first span is 0.05, so the observations with wind speed smaller or larger than 0.05 will have a weaker effect on the final result. The longer the distance between 0.05 is, the weaker the effect is. The effect is reflected in the weight matrix in the equations to perform least square minimization to find the optimal regression parameters.

# 3.1,  Nominal Wind Speed

ECMWF wind forecast data includes two sets of wind, which is the one at 10 m above ground level and the one at 100 m, respectively. Each set is composed of two number, representing the zonal component and the meridional component. The zonal component is the West-East projection of the wind forecast, and the meridional component is the South-North projection. The wind speed before projection is the square root of the sum of squared components. The radian degree and degree can be calculated using the inverse trigonometric function.

```R
dat <- read.csv("Data/TrainData3.csv", header = T)
vecU10 <- dat[, 3]
vecV10 <- dat[, 4]
vecU100 <- dat[, 5]
vecV100 <- dat[, 6]
# Angle related data
vecCos100 <- vecU100 / sqrt(vecU100^2 + vecV100^2)
vecCos10 <- vecU10 / sqrt(vecU10^2 + vecV10^2)
vecDegree100 <- acos(vecCos100) * 180 / pi
vecDegree100[vecV100 < 0] <- 360 - vecDegree100[vecV100 < 0]
```

As for how to define the wind speed in model with two sets, a linear combination of wind speed before projection from the two sets can be used. The coefficient `alpha` can be determined by cross-validation.

```R
calNorminalSpeed <- function(alpha, datf){
    vec_speed <- (1 - alpha) * sqrt(datf$u10^2 + datf$v10^2) + alpha * sqrt(datf$u100^2 + datf$v100^2)
    return(vec_speed)
}
```

# 3.2,  Kernals in Local Regression

The arrangement of kernals can make a difference in the final result.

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

# 3.3,  Weighted Least Square Estimation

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

# 3.4,  One Possible Set of Kernals of Wind Speed

A local regression model can be visualized in the following graph.

![Local Regression of Wind Speed and Power Output](https://github.com/edxu96/WindPowerPrediction/blob/master/images/103.png)

The spans between data points with nominal wind speed lower than 0.7 are shorter than those greater than 0.7. Short spans can model more sensitive relationship, while longer spans are more robust to bad-behaved data. The code in file `PreLocalReg.R` is:

```R
vecKernal <- rep(NA, 25)
vecKernal[1:21] <- seq(0, 0.7, by = 0.7 / 20)
vecKernal[21:25] <- seq(0.7, 1.2, by = 0.5 / 4)
```

```
vecKernal = [0, 0.035, 0.07, 0.105, 0.14, 0.175, 0.21, 0.245, 0.28, 0.315, 0.35, 0.385, 0.42, 0.455, 0.49, 0.525, 0.56, 0.595, 0.63, 0.665, 0.7, 0.825, 0.95, 1.075, 1.2]
```

# 3.5,  Prediction using Local Regression Model

 To predict the y value given x, we can use the linear interpolation method. Find two adjacent kernals with one smaller than x, and the other one bigger than x, then the predicted value is the linear interpolation of the two kernal values, which is done by the following function.

```R
predLinearInter <- function(vecX, vecKernal, vecKernalValue){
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
        y1 <- vecKernalValue[j]
        y2 <- vecKernalValue[(j + 1)]
        vecPred[i] <- y1 + (x - x1) * (y2 - y1) / (x2 - x1)
    }
    return(vecPred)
}
```

# 3.6,  Examples of the Calculation Result

```
--------------------------------------------------------------------------------
---- Calculate kernal value for 9-th kernalSeason ------------------------------
kernal = 0 ; vecBeta = [0.0402275194306633, 0.614539625919734]
kernal = 0.035 ; vecBeta = [0.0157175629773086, 0.955725538124949]
kernal = 0.07 ; vecBeta = [-0.0209320065804899, 1.34938869320059]
kernal = 0.105 ; vecBeta = [-0.0725252916035487, 1.78695327087631]
kernal = 0.14 ; vecBeta = [-0.130267278941278, 2.18630344260263]
kernal = 0.175 ; vecBeta = [-0.172553090493265, 2.43201097008515]
kernal = 0.21 ; vecBeta = [-0.186315828071292, 2.50130516363552]
kernal = 0.245 ; vecBeta = [-0.187738254247862, 2.50724545935893]
kernal = 0.28 ; vecBeta = [-0.203731661653259, 2.56762558539432]
kernal = 0.315 ; vecBeta = [-0.220344520556111, 2.62529604172235]
kernal = 0.35 ; vecBeta = [-0.183038814330967, 2.51160203998893]
kernal = 0.385 ; vecBeta = [-0.058850442253599, 2.16272976547523]
kernal = 0.42 ; vecBeta = [0.122628142906908, 1.69289083517359]
kernal = 0.455 ; vecBeta = [0.293431265503329, 1.2829342625256]
kernal = 0.49 ; vecBeta = [0.422885025859268, 0.993941160731298]
kernal = 0.525 ; vecBeta = [0.531264640982307, 0.768332818515898]
kernal = 0.56 ; vecBeta = [0.631763447890267, 0.572414801691407]
kernal = 0.595 ; vecBeta = [0.716758090979151, 0.416959114511236]
kernal = 0.63 ; vecBeta = [0.784072740105445, 0.301239543554832]
kernal = 0.665 ; vecBeta = [0.833034909094271, 0.221650568903235]
kernal = 0.7 ; vecBeta = [0.865697657807285, 0.171112054799029]
kernal = 0.825 ; vecBeta = [0.930240964006855, 0.0792041197290055]
kernal = 0.95 ; vecBeta = [0.986221947648503, 0.013249860463073]
kernal = 1.075 ; vecBeta = [0.997709726401819, 0.00153517744951705]
kernal = 1.2 ; vecBeta = [1.00340425456903, -0.00398608376108058]
9-th vecKernalValue = [0.0402275194306633, 0.0491679568116819,
0.0735252019435517, 0.115104801838464, 0.17581520302309, 0.253048829271636,
0.338958256292166, 0.426536883295075, 0.51520350225715, 0.60662373258643,
0.696021899665157, 0.773800517454363, 0.833642293679814, 0.877166354952476,
0.909916194617604, 0.934639370703153, 0.952315736837455, 0.964848764113336,
0.973853652544989, 0.980432537414922, 0.985476096166605, 0.995584362783285,
0.998809315088422, 0.99936004216005, 0.99862095405573]
```
