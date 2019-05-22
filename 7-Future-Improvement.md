There still many parameters need to be optimized, like the length of spans in local regression.

```
RMSE = 11.43747
```

# 6.1,  Optimization of the Structure of Tree

```R
# Index for tree
lenInterval <- 360 / numConCoef
invLenInterval <- 1 / lenInterval
vecDegree <- round(vecAngle100 * invLenInterval)
vecDegree[vecDegree == 0] <- numConCoef
```

<!---
# 6.2,  Approximation to Optimize

Optimize each step

--->
