1. Clone the rest-hdfs-reading repository:
```bash
git clone https://github.com/yohannj/rest-hdfs-reading.git
```
2. Start all services
```bash
cd rest-hdfs-reading/docker

# Start a swarm to run the services on
docker swarm init

# Start all services
docker stack deploy -c docker-compose.yml rest-hdfs-reading
```
3. Wait for all services to start

Dependencies between services are hardly managed for the moment. Some "sleep" have been hard coded to ensure mandatory services start first. For example, the namenode should be up and running before the datanode.

General rule is: after stack deploy -> wait one minute and everything will be started.

**Note:** The first time one deploy the stack, all the docker images will be downloaded.
As it will take some time, services order might not have been respected. Stop all services (see next steps) and restart them.

4. Do your benchs

5. Stop all services
```bash
docker stack rm rest-hdfs-reading
# If you want, quit the swarm: docker swarm leave --force
```