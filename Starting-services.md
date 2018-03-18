Here, you will learn to start all services at once.
Those services are:
* Hadoop: 1 namenode, 1 resources manager, 1 history servicer, 1 node manager, 1 datanode
* Spark: 1 master, 1 slave, 1 history service
* Ignite: 1 node
* Drill: 1 node
* Zookeeper: 3 nodes (to form a quorum)

# Getting the services up and running
## Installation
**Step 1:** Create an account on github and fork the rest-hdfs-reading project.

**Step 2:** Checkout the code, replace <username> by your github username.
```bash
$> git clone https://github.com/<username>/rest-hdfs-reading.git
$> cd rest-hdfs-reading/
```
**Step 3:** Prepare your docker swarm (cluster of node that will run the services)
To run all services locally:
```bash
$> docker swarm init
```
**Step 4:** Start all services in order to download their docker images.
```bash
$> cd docker
$> docker stack deploy -c docker-compose.yml rest-hdfs-reading
```
**Step 5:** Stop all services

Some services depends on each other for their startup, these dependencies are not yet correctly managed on the first run. Finish the installation with:
```bash
$> docker stack rm rest-hdfs-reading
# If you want, quit the swarm: docker swarm leave --force
```

## Start all services
**Step 1:** Start all services on the docker swarm
```bash
$> cd </path/to/rest-hdfs-reading>/docker
$> docker stack deploy -c docker-compose.yml rest-hdfs-reading
```
**Step 2:** Wait for all services to start, around 40s

Services that do not rely on another one start without waiting. Those that rely on another service start after 20s. One exception is drill that will be completely up and running after 40s.

## Stop all services
**Step 1:** Start all services on the docker swarm
```bash
$> docker stack rm rest-hdfs-reading
```