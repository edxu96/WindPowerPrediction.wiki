
# Test 1

```
# strNameTrain <- "Data/TrainData3.csv"
# strNamePred  <- "Data/WeatherForecastInput3.csv"
# strNameVali  <- "Data/TrainData4.csv"  # Data for validation is the tail data in training data in next session
```

## Test 1.1

|`numFold`|`numIte`|`outputSeries`|`wheOutput`|`wheVali`|`numConCoef`|`deltaKernalSeasonPred`|
|:---:    |:---:   |:---:         |:---:      |:---:    |:---:       |:---:                  |
| 10      | 1      | 4            | T         | T       | 360        | 0                     |

```
RMSE = 11.65708
```

## Test 1.2

|`numFold`|`numIte`|`outputSeries`|`wheOutput`|`wheVali`|`numConCoef`|`deltaKernalSeasonPred`|
|:---:    |:---:   |:---:         |:---:      |:---:    |:---:       |:---:                  |
| 10      | 1      | 8            | F         | T       | 360        | numPred / 2           |

```
rootMeanSquaredError = 11.40609%
```

So we should set the center of prediction period as the kernalSeason.

## Test 1.3

|`numFold`|`numIte`|`outputSeries`|`wheOutput`|`wheVali`|`numConCoef`|`deltaKernalSeasonPred`|
|:---:    |:---:   |:---:         |:---:      |:---:    |:---:       |:---:                  |
| 10      | 3      | 5            | F         | T       | 360        | numPred / 2           |

```
RMSE = 13.70948
```

## Test 1.4

|`numFold`|`numIte`|`outputSeries`|`wheOutput`|`wheVali`|`numConCoef`|`deltaKernalSeasonPred`|
|:---:    |:---:   |:---:         |:---:      |:---:    |:---:       |:---:                  |
| 10      | 1      | 10            | F         | T       | 720        | numPred / 2           |

```
Validation Result: rootMeanSquaredError = 11.62938%
```

# Test 2

```
# strNameTrain <- "Data/TrainData4.csv"
# strNamePred  <- "Data/WeatherForecastInput4.csv"
```

|`numFold`|`numIte`|`outputSeries`|`wheOutput`|`wheVali`|`numConCoef`|`deltaKernalSeasonPred`|
|:---:    |:---:   |:---:         |:---:      |:---:    |:---:       |:---:                  |
| 10      | 1      | 6            | F         | F       | 360        | numPred / 2           |
