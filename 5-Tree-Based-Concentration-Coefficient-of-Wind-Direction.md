
Wind from different directions can make a difference in the wind power output. A tree with 360 leaves representing every degree all around the wind farm.

# 5.3,  Optimize the Concentration Coefficients

The averaged local regression model is used to cross validate the coefficients.
```R
#' Function to calculate the vecOptimPar
optimWindDirection <- function(ite, listVecKernalValue, vecKernalSeason, dat = datfTrain){
    vecOptimPar <- rep(1.0, 360)
    vecOptimObj <- rep(NA, 360)
    for (i in 1:360) {
        resultOptim <- optimize(validateCoefWindDirec, position = i, vecKernal = vecKernal,
            listVecKernalValue = listVecKernalValue, numFold = numFold, dat = datfTrain, lower = 0.6, upper = 1.1)
        vecOptimPar[i] <- resultOptim$minimum
        vecOptimObj[i] <- resultOptim$objective
        cat(ite, "-th Iteration. at ", i, ", optimPar = ", vecOptimPar[i], ", optimObj = ",
            vecOptimObj[i], "\n", sep = "")
        # cat("--------------------------------------------------------------------------------\n")
    }
    return(listResult = list(par = vecOptimPar, obj = vecOptimObj))
}
```

It's more reasonable to reconstruct the regression model for every coefficients. However, the effect of single coefficients on the model is insignificant, while the time needed is too much. 

![Wind Rose Diagram of Wind Speed all around the Wind Farm](https://github.com/edxu96/WindPowerPrediction/blob/master/Image/104.png)

# 5.2,  Concentrate the Wind Speed

The wind speed in training data and prediction data can be concentrated to make more accurate prediction using the following function.

```R
updateWindSpeedCenter <- function(vecPar, dat){
    for (i in 1:360) {
        dat$speed.center[dat$degree100 == i] <- dat$speed.center[dat$degree100 == i] * vecPar[i]
    }
    return(dat$speed.center)
}
```
