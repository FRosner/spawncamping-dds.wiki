## Available Functions

### Pie Charts

#### groupAndPie

```scala
groupAndPie(readyToGroup: RDD[(K, N)])(implicit num: Numeric[N])
```

Computes a pie chart vizualizing the sum of the numeric values per group. The input assumes that there are key-value pairs in each row, where the key can be used for grouping. DDS will sum the values for each group.

#### pieGroups

```scala
pieGroups(grouped: RDD[(K, Iterable[N])])(implicit num: Numeric[N])
```

Computes a pie chart visualizing the sum of the numeric values per group. The input assumes that there is one row per group and is usually a result of a group-by operation on an RDD.

