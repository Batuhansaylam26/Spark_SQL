# DataFrames and SQL

Spark can run the same
transformations, regardless of the language, in the exact same way. You can express your
business logic in SQL or DataFrames (either in R, Python, Scala, or Java) and Spark will
compile that logic down to an underlying plan (that you can see in the explain plan) before
actually executing your code. With Spark SQL, you can register any DataFrame as a table or
view (a temporary table) and query it using pure SQL. There is no performance difference
between writing SQL queries or writing DataFrame code, they both “compile” to the same
underlying plan that we specify in DataFrame code.</p>

You can make any DataFrame into a table or view with one simple method call:</br>

For both scala and python:
```Scala
df.createOrReplaceTempView("df")
```

Firstly, the count of the destinations is queried.

For scala:
```scala
val sqlWay = spark.sql("""select DEST_COUNTRY_NAME, count(1) from df group by DEST_COUNTRY_NAME""")
sqlWay.explain
```
For python:
```python
sqlWay = spark.sql("""select DEST_COUNTRY_NAME, count(1) from df group by DEST_COUNTRY_NAME""")
sqlWay.explain()
```

Output: 
```bash
warning: 1 deprecation (since 2.13.3); for details, enable `:setting -deprecation` or `:replay -deprecation`
== Physical Plan ==
AdaptiveSparkPlan isFinalPlan=false
+- HashAggregate(keys=[DEST_COUNTRY_NAME#40], functions=[count(1)])
   +- Exchange hashpartitioning(DEST_COUNTRY_NAME#40, 200), ENSURE_REQUIREMENTS, [plan_id=55]
      +- HashAggregate(keys=[DEST_COUNTRY_NAME#40], functions=[partial_count(1)])
         +- FileScan csv [DEST_COUNTRY_NAME#40] Batched: false, DataFilters: [], Format: CSV, Location: InMemoryFileIndex(1 paths)[file:/home/batuhansaylam/Desktop/Big-Data_Spark/End-To-End_Example_Spa..., PartitionFilters: [], PushedFilters: [], ReadSchema: struct<DEST_COUNTRY_NAME:string>
```


Also, we can do it in dataframe.
For scala:
```scala 
val dataFrameWay = df.groupBy('DEST_COUNTRY_NAME).count()
dataFrameWay.explain
```
For python:
```python
dataFrameWay = df.groupBy('DEST_COUNTRY_NAME).count()')
dataFrameWay.explain()
```
Output:
```bash
warning: 1 deprecation (since 2.13.3); for details, enable `:setting -deprecation` or `:replay -deprecation`
== Physical Plan ==
AdaptiveSparkPlan isFinalPlan=false
+- HashAggregate(keys=[DEST_COUNTRY_NAME#40], functions=[count(1)])
   +- Exchange hashpartitioning(DEST_COUNTRY_NAME#40, 200), ENSURE_REQUIREMENTS, [plan_id=68]
      +- HashAggregate(keys=[DEST_COUNTRY_NAME#40], functions=[partial_count(1)])
         +- FileScan csv [DEST_COUNTRY_NAME#40] Batched: false, DataFilters: [], Format: CSV, Location: InMemoryFileIndex(1 paths)[file:/home/batuhansaylam/Desktop/Big-Data_Spark/End-To-End_Example_Spa..., PartitionFilters: [], PushedFilters: [], ReadSchema: struct<DEST_COUNTRY_NAME:string>
```