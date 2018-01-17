# Carbon Monoxide Daily Summary

## Why using this dataset

The **Carbon Monoxide Daily Summary** is available on Kaggle, it proposes daily data over 27 years.
The dataset contains more than 2Gb of data, partitioned over 8 million rows.

This dataset is aimed to provide a quick benchmark for single node clusters.

## Setup the dataset

**Step 1:** Create on account on [Kaggle](https://www.kaggle.com)

**Step 2:** Download and extract the dataset: https://www.kaggle.com/epa/carbon-monoxide/downloads/carbon-monoxide.zip

**Step 3:** Send the file on HDFS
```
$> hdfs dfs -mkdir -p /user/hadoop/rest-hdfs-reading/datasets
$> hdfs dfs -put epa_co_daily_summary.csv /user/hadoop/rest-hdfs-reading/datasets
```

**Step 4:** Create four copy of the dataset in Parquet format. The format used to store the data on HDFS has an importance for benchmarks. Having four copy serves to try different number of files and verify if sorting each file can lead to better performance.
```
$> spark-shell
$> import org.apache.spark.sql.types.IntegerType
$> spark.read.option("header", "true").option("inferSchema", "true").csv("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.csv").write.format("parquet").save("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.pqt")
$> spark.read.option("header", "true").option("inferSchema", "true").csv("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.csv").sortWithinPartitions("date_local").write.format("parquet").save("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary_sorted.pqt")
$> spark.read.option("header", "true").option("inferSchema", "true").csv("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.csv").repartition(8).write.format("parquet").save("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary_partitioned.pqt")
$> spark.read.option("header", "true").option("inferSchema", "true").csv("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.csv").repartition(8).sortWithinPartitions("date_local").write.format("parquet").save("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary_partitioned_sorted.pqt")
$> spark.read.option("header", "true").option("inferSchema", "true").csv("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.csv").withColumn("date_local", from_unixtime(unix_timestamp($"date_local"), "yyyyMMdd").cast(IntegerType)).repartition(8).sortWithinPartitions("date_local").write.format("parquet").save("/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary_new_type_partitioned_sorted.pqt")
$> :q
```