
Wind from different directions can make a difference in the wind power output. Although one wind turbine itself is robust to the wind direction, there is significant shadow effect, which has a negative effect on the power output of the whole wind farm. The shadow effect varies in different directions.

A tree with 360 leaves representing every degree all around the wind farm.

# 5.1,  Optimize the Concentration Coefficients

The averaged local regression model is used in the cross-validation the coefficients. It may be more accurate to use the model with concentrated wind speed, but the modelling process needs too much time. Besides, the wind speed concentrated by only one coefficients has little influence on the final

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

# 5.3,  Examples of Optimization Result

These are the optimized concentration coefficients in 4-th test. There are obvious

```
1-th Iteration. at 260, optimPar = 1.068606, optimObj = 58.24451
1-th Iteration. at 261, optimPar = 0.9412621, optimObj = 58.24441
1-th Iteration. at 262, optimPar = 0.9643824, optimObj = 58.24595
1-th Iteration. at 263, optimPar = 1.025358, optimObj = 58.24633
1-th Iteration. at 264, optimPar = 0.9994292, optimObj = 58.2467
1-th Iteration. at 265, optimPar = 1.09995, optimObj = 58.2429
1-th Iteration. at 266, optimPar = 1.037763, optimObj = 58.24611
1-th Iteration. at 267, optimPar = 0.8770755, optimObj = 58.23961
1-th Iteration. at 268, optimPar = 1.064732, optimObj = 58.24297
1-th Iteration. at 269, optimPar = 1.078074, optimObj = 58.24351
1-th Iteration. at 270, optimPar = 1.099436, optimObj = 58.24216
1-th Iteration. at 271, optimPar = 0.8828227, optimObj = 58.24404
1-th Iteration. at 272, optimPar = 0.917753, optimObj = 58.24376
1-th Iteration. at 273, optimPar = 1.07281, optimObj = 58.24392
1-th Iteration. at 274, optimPar = 0.9966759, optimObj = 58.24669
1-th Iteration. at 275, optimPar = 0.9476346, optimObj = 58.24378
1-th Iteration. at 276, optimPar = 0.9940657, optimObj = 58.24666
1-th Iteration. at 277, optimPar = 0.9612467, optimObj = 58.24548
1-th Iteration. at 278, optimPar = 0.9508282, optimObj = 58.24409
1-th Iteration. at 279, optimPar = 1.077333, optimObj = 58.24007
```
