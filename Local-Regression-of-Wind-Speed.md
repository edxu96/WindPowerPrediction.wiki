# 2, Local Regression of Wind Speed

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


![Local Regression of Wind Speed and Power Output](https://github.com/edxu96/WindPowerPrediction/blob/master/Image/103.png)

The spans between data points with nominal wind speed lower than 0.7 are shorter than those greater than 0.7. Short spans can model more sensitive relationship, while longer spans are more robust to bad-behaved data.
