```
from pyspark.sql import Window
from pyspark.sql import functions as F

def marked_value(df, 
                 column_value, 
                 column_marker, 
                 columns_groupby, 
                 columns_orderby, 
                 occurence, 
                 interval, 
                 target_name="marked_result"):


    func = {"last": F.last,
            "first": F.first}[occurence]

    marker = F.col(column_marker).eqNullSafe(True).cast("integer")

    # define windows
    window = Window.partitionBy(columns_groupby).orderBy(columns_orderby)
    window_flag = Window.partitionBy(columns_groupby + ["flag_cum_clean"]) \
        .orderBy(columns_orderby) \
        .rowsBetween(Window.unboundedPreceding, \
                     Window.unboundedFollowing)

    # flag helper columns
    flag_cum = F.sum(marker).over(window)
    flag_cum_clean = F.when(flag_cum == interval, 1).otherwise(0)
    df = df.withColumn("flag_cum", flag_cum)
    df = df.withColumn("flag_cum_clean", flag_cum_clean)

    # actual value
    cond = F.col("flag_cum") == interval
    expr = func(column_value, ignorenulls=True).over(window_flag)
    df = df.withColumn(target_name, F.when(cond, expr))

    # drop helper columns
    df = df.drop("flag_cum", "flag_cum_clean")
    
    return df
```

## Test data
```
# cols: order, marker, value

data = [[1, 1,    False,  0],
        [1, 2,    False,  1],
        [1, 3,    True,   2],
        [1, 4,    False,  3],
        [1, 5,    True,   4],
        [1, 6,    False,  5],
        [1, 7,    False,  6],
        [1, 8,    True,   7],
        [1, 9,    False,  8]]

dftp = pd.DataFrame(data, columns=["groupby", "order", "marker", "value"])
```

