# Rest HDFS reading
**Rest HDFS reading** regroups tools that allow reading data on HDFS in a synchronous fashion.
The goal is to propose installation guide and benchmark instructions for a variety of solutions that answer different needs. (Performance oriented, cost savvy, etc.)

## Why working on such a project
Gathering data is one thing, but accessing it in real time is another thing. In the case of analytics in particular, a lot of tools exist to query/process data, and there is a lack of benchmarks on that matter to decide which one should be used.

That’s also a way to learn about different tools and solutions.

## Prerequisites before trying any proposed solution
Right now, it is expected to have both a Hadoop and Spark cluster, configured with Yarn. No installation guides are proposed for those.

As some solutions need to compile code, [Gradle](https://gradle.org/) is also expected.

Finally, only GNU/Linux is supported.

## Solutions
[Apache-Drill](https://github.com/yohannj/rest-hdfs-reading/wiki/Apache-Drill), a query engine to read HDFS data.

[Apache-Ignite](https://github.com/yohannj/rest-hdfs-reading/wiki/Apache-Ignite), proposed as an in memory file system over HDFS (installation only for the moment).

[Apache-Spark](https://github.com/yohannj/rest-hdfs-reading/wiki/Web-service-on-Spark), a long-running job working as a WebService.

## Benchmark
[Datasets](https://github.com/yohannj/rest-hdfs-reading/wiki/Datasets) that will be used for benchmarks later.