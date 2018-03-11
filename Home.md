# Rest HDFS reading
**Rest HDFS reading** regroups tools that allow reading data on HDFS in a synchronous fashion.
The goal is to propose installation guide and benchmark instructions for a variety of solutions that answer different needs. (Performance oriented, cost savvy, etc.)

## Why working on such a project
Gathering data is one thing, but accessing it in real time is another thing. In the case of analytics in particular, a lot of tools exist to query/process data, and there is a lack of benchmarks on that matter to decide which one should be used.

That’s also a way to learn about different tools and solutions.

## Prerequisites before trying any proposed solution
In order to have a clean benchmark environment, with reproduicable results, services are running with [Docker](https://www.docker.com/).

Some solutions need to compile code, for this purpose [Gradle](https://gradle.org/) is expected.

## Solutions / Technology used
[Apache-Drill](https://drill.apache.org/), a query engine to read HDFS data.

[Apache-Ignite](https://ignite.apache.org/), used as an in memory file system over HDFS.

A WebService running on [Apache-Spark](https://spark.apache.org/) as a long-running job. Serves as an alternative to Apache-Drill to query HDFS data.

## Getting started
[Datasets](https://github.com/yohannj/rest-hdfs-reading/wiki/Datasets) that can be used for benchmarks.