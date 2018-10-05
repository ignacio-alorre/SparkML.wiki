This is an experiment

```scala
val details_actuals_delays_cleansedFeteng3 = finalPipeline.transform(details_actuals_delays_cleansedFeteng2)
.withColumn("deplocaltimePCA",getItem($"depTimePCA",lit(0)))
.withColumn("depquarterofdayPCA",getItem($"depTimePCA",lit(1)))
.withColumn("depdaynightPCA",getItem($"depTimePCA",lit(2)))
.withColumn("arrlocaltimePCA",getItem($"arrTimePCA",lit(0)))
.withColumn("arrquarterofdayPCA",getItem($"arrTimePCA",lit(1)))
.withColumn("arrdaynightPCA",getItem($"arrTimePCA",lit(2)))
```

The output

![](https://github.com/ignacio-alorre/SparkML/blob/master/PCA/pcaEx1.jpg)