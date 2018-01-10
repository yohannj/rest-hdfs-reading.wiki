As a general computation engine, Spark is not optimized for this kind of workload. However, it proposes a great deal of flexibility and can store data in memory.

# Getting the web service up and running

**Step 1:** Create an account on github and fork the rest-hdfs-reading project.

**Step 2:** Checkout the code.
```
$> git clone https://github.com/<username>/rest-hdfs-reading
$> cd rest-hdfs-reading/SparkWebService
```

**Step 3:** Build
```
$> gradle fatJar
```

**Step 4:** Make sure spark is running, then launch the WebService on Spark, do not hesitate to tweak the memory/cores attributed.

TIP: Asking for the same number of partitions as the number of cores available provides acceptable performance for jobs running is seconds or less. Not enough partitions may lead to unused resources. Too much partitions will add unwanted overhead and shuffles.

```
$> spark-submit --class main.Main --master spark://<spark_master_address> --deploy-mode cluster --executor-memory 3G --total-executor-cores 5 --conf spark.sql.shuffle.partitions=5 --conf spark.ui.showConsoleProgress=false /home/hadoop/applications/SparkWebService.jar
```

# Web service entry points

## Load data in memory

At first, the web services knows no data. In order to have acceptable performance from the get go when querying the data, it has to already be in memory.

To load data, send a POST request to http://<driver_address>:1337/load. The body follows the following structure:
```
{
	"aggregationColumns": "csv_separated_column_names",
	"path": "/path/to/the/file/to/read",
	"viewName": "view_name_used_later_for_querying"
}
```

## Query data

The project is using Spark SQL under the hood to query data. To do so send a POST request to http://<driver_address>:1337/query. The body follows the following structure:
```
{
	"query": "SELECT ... FROM view_name_specified_earlier_when_loading_data ..."
}
```
# Benchmark

## Load data
Send a POST request to http://<driver_address>:1337/load, with the following body
```
{
	"aggregationColumns": "state_code,county_code,site_num,parameter_code,poc,latitude,longitude,datum,parameter_name,sample_duration,pollutant_standard,date_local,units_of_measure,event_type,first_max_value,first_max_hour,aqi,method_code,method_name,local_site_name,address,state_name,county_name,city_name,cbsa_name,date_of_last_change",
	"path": "/user/hadoop/epa_co_daily_summary.pqt",
	"viewName": "my_view"
}
```

## Query data

### Single output row
Send a POST request to http://<driver_address>:1337/query, with the following body
```
{
	"query": "SELECT sum(observation_count) FROM my_view"
}
```

### Some aggregates
Send a POST request to http://<driver_address>:1337/query, with the following body
```
{
	"query": "SELECT state_code,county_code,site_num,parameter_code,poc,latitude,longitude,sum(observation_count) FROM my_view GROUP BY state_code,county_code,site_num,parameter_code,poc,latitude,longitude"
}
```