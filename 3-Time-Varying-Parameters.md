# 3,  Time Varying Parameters

The relationship is changing. It may change gradually or seasonally. Different kernals for adaptive model and weight function can be used.

## 3.1,  Latest Model with Sliding Window

The easiest weight function is to use the sliding window. The observations outside the time window are not accounted.

![Adaptive Local Regression with Sliding Window of Wind Speed and Power Output](https://github.com/edxu96/WindPowerPrediction/blob/master/Image/102.png)

## 3.2,  Seasonal Adaptive Model

The seasonal effect on the relationship can also be very significant.

![Seasonal Adaptive Local Regression of Wind Speed and Power Output](https://github.com/edxu96/WindPowerPrediction/blob/master/Image/101.png)
