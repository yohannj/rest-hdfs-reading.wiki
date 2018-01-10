Drill is a query engine to read data on HDFS, and propose a REST interface. Seems pretty much what we want here. 
What Drill does is to read the data on the fly from where it is stored, and forget everything about it afterwards.

# Getting the web service up and running
## Installation
**Step 1:** Create an account on github and fork the rest-hdfs-reading project.

**Step 2:** Checkout the code.
```
$> git clone https://github.com/<username>/rest-hdfs-reading
$> cd rest-hdfs-reading/
```

**Step 3:** Install Drill in your current folder (replace </path/to/rest-hdfs-reading>). The script download the latest version of Drill, create a folder apache-drill-<download-version> and a symbolic link apache-drill.

**From now on, $DRILL_HOME refers to the path to the symbolic link apache-drill.**
```
$> </path/to/rest-hdfs-reading>/install_scripts/install_drill.sh
```

## Start Drill
After starting Drill, allow it to read HDFS data.
```
$> $DRILL_HOME/bin/drill-embedded
$> curl -X POST -H "Content-Type: application/json" -d '{"name":"hdfs", "config": {"type": "file", "enabled": true, "connection": "hdfs://<hdfs_master_server_address>:9000/", "workspaces": { "root": { "location": "/", "writable": false, "defaultInputFormat": null}}, "formats": null}}' http://<drill_server_address>:8047/storage/hdfs.json
```

## Stop Drill
```
0: jdbc:drill:zk=local> !quit
```

# Query data
Send a POST request to http://<drill_server_address>:8047/query.json. The body follows the following structure (for SQL query):
```
{
	"queryType": "SQL"
	"query": "SELECT ... FROM hdfs.`/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.pqt` ..."
}
```
# Benchmark
## Single output row
Send a POST request to http://<drill_server_address>:8047/query.json, with the following body
```
{
	"queryType" : "SQL",
	"query" : "SELECT sum(observation_count) FROM hdfs.`/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.pqt`"
}
```

## Some aggregates
Send a POST request to http://<drill_server_address>:8047/query.json, with the following body
```
{
	"queryType" : "SQL",
	"query": "SELECT state_code,county_code,site_num,parameter_code,poc,latitude,longitude,sum(observation_count) FROM hdfs.`/user/hadoop/rest-hdfs-reading/datasets/epa_co_daily_summary.pqt` GROUP BY state_code,county_code,site_num,parameter_code,poc,latitude,longitude"
}
```