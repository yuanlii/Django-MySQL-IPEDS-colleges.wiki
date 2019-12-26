- This tutorial can be found [here](https://debezium.io/documentation/reference/0.10/tutorial.html)
- more references:
  - [Debezium Connector for MySQL](https://debezium.io/documentation/reference/0.10/connectors/mysql.html)
  - [debezium/debezium-examples](https://github.com/debezium/debezium-examples/tree/master/tutorial#using-mysql-and-the-avro-message-format)
  - [kafka-stack-docker-compose](https://github.com/simplesteph/kafka-stack-docker-compose)
    - linkedin course learning materials => good for advanced topics when need to set up Kafka in Docker (write your own version of Docker compose files!)


### Setup
1.Start `ZooKeeper`:
```
$ docker run -it --rm --name zookeeper -p 2181:2181 -p 2888:2888 -p 3888:3888 debezium/zookeeper:1.0
```

2.Start `Kafka`:
since error message shows port 9092 has already been used. Tried `9095` instead:
```
$ docker run -it --rm --name kafka -p 9095:9095 --link zookeeper:zookeeper debezium/kafka:1.0
```

3.__Start a MySQL database:__
```
$ docker run -it --rm --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=debezium -e MYSQL_USER=mysqluser -e MYSQL_PASSWORD=mysqlpw debezium/example-mysql:1.0
```
* notice that need to shut down the local mySQL instance first (otherwise, port 3306 will be duplicated and failed to start MySQL instance in docker)

If success, can see the message:
```
2019-12-01T08:13:03.909097Z 0 [Note] mysqld: ready for connections.
Version: '5.7.28-log'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server (GPL)
```

4.__Start a MySQL command line client:__
```
$ docker run -it --rm --name mysqlterm --link mysql --rm mysql:5.7 sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'
```
If success, will be able to access mySql command line:
```
mysql>
```
Can play around with the mysql database a bit.

5.__Start Kafka connect:__
```
$ docker run -it --rm --name connect -p 8083:8083 -e GROUP_ID=1 -e CONFIG_STORAGE_TOPIC=my_connect_configs -e OFFSET_STORAGE_TOPIC=my_connect_offsets -e STATUS_STORAGE_TOPIC=my_connect_statuses --link zookeeper:zookeeper --link kafka:kafka --link mysql:mysql debezium/connect:1.0
```
alternative:
```
$ docker run -it --rm --name connect -p 8083:8083 -e GROUP_ID=1 -e CONFIG_STORAGE_TOPIC=my_connect_configs -e OFFSET_STORAGE_TOPIC=my_connect_offsets -e STATUS_STORAGE_TOPIC=my_connect_statuses --link zookeeper:zookeeper --link kafka:kafka --link mysql:mysql debezium/connect:0.10
```

output looks like:
```
2019-12-01 08:29:08,151 INFO   ||  [Worker clientId=connect-1, groupId=1] Finished starting connectors and tasks   [org.apache.kafka.connect.runtime.distributed.DistributedHerder]
```

then check the status of Kafka Connect service:
```
$ curl -H "Accept:application/json" localhost:8083/

```
check the list of connectors, again using your IP address in place of localhost:
```
$ curl -H "Accept:application/json" localhost:8083/connectors/
```

### Stop Docker containers
After all the works done, can stop the containers by using:
```
$ docker stop mysqlterm watcher connect mysql kafka zookeeper
```
Since we used the --rm flag when starting the connectors, Docker should remove them right after it stops them.

Use the following to check the container status in docker: 
```
$ docker ps -a 
```
If any are still running, simply stop them using docker stop <name> or docker stop <containerId>

### Next step
Can use `docker compose` (file can be found in the [debezium example repo](https://github.com/debezium/debezium-examples/tree/master/tutorial))
We provide Docker Compose files for running the tutorial with MySQL, Postgres, MongoDB, SQL Server and Oracle.
*from official documentation

__example: set up Kafka with mysql using docker-compose__
can run & execute `debezium-connect-mysql.sh` directly =>
1) `docker-compose-mysql.yaml`
```
version: '2'
services:
  zookeeper:
    image: debezium/zookeeper:${DEBEZIUM_VERSION}
    ports:
     - 2181:2181
     - 2888:2888
     - 3888:3888
  kafka:
    image: debezium/kafka:${DEBEZIUM_VERSION}
    ports:
     - 9092:9092
    links:
     - zookeeper
    environment:
     - ZOOKEEPER_CONNECT=zookeeper:2181
  mysql:
    image: debezium/example-mysql:${DEBEZIUM_VERSION}
    ports:
     - 3306:3306
    environment:
     - MYSQL_ROOT_PASSWORD=debezium
     - MYSQL_USER=mysqluser
     - MYSQL_PASSWORD=mysqlpw
  connect:
    image: debezium/connect:${DEBEZIUM_VERSION}
    ports:
     - 8083:8083
    links:
     - kafka
     - mysql
    environment:
     - BOOTSTRAP_SERVERS=kafka:9092
     - GROUP_ID=1
     - CONFIG_STORAGE_TOPIC=my_connect_configs
     - OFFSET_STORAGE_TOPIC=my_connect_offsets
     - STATUS_STORAGE_TOPIC=my_connect_statuses

```
2) `debezium-connect-mysql.sh`
```
# Start the topology as defined in http://debezium.io/docs/tutorial/
export DEBEZIUM_VERSION=0.10
docker-compose -f docker-compose-mysql.yaml up

# Start MySQL connector
curl -i -X POST -H "Accept:application/json" -H  "Content-Type:application/json" http://localhost:8083/connectors/ -d @register-mysql.json

# Consume messages from a Debezium topic
docker-compose -f docker-compose-mysql.yaml exec kafka /kafka/bin/kafka-console-consumer.sh \
    --bootstrap-server kafka:9092 \
    --from-beginning \
    --property print.key=true \
    --topic dbserver1.inventory.customers

# Modify records in the database via MySQL client
docker-compose -f docker-compose-mysql.yaml exec mysql bash -c 'mysql -u $MYSQL_USER -p$MYSQL_PASSWORD inventory'

# Shut down the cluster
docker-compose -f docker-compose-mysql.yaml down
```





