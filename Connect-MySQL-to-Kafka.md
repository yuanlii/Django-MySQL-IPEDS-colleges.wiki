Start ZooKeeper:
```
$ docker run -it --rm --name zookeeper -p 2181:2181 -p 2888:2888 -p 3888:3888 debezium/zookeeper:1.0
```

Start Kafka:
since error message shows port 9092 has already been used. Tried `9095` instead:
```
$ docker run -it --rm --name kafka -p 9095:9095 --link zookeeper:zookeeper debezium/kafka:1.0
```

__Start a MySQL database:__
```
$ docker run -it --rm --name mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=debezium -e MYSQL_USER=mysqluser -e MYSQL_PASSWORD=mysqlpw debezium/example-mysql:1.0
```
* notice that need to shut down the local mySQL instance first (otherwise, port 3306 will be duplicated and failed to start MySQL instance in docker)

If success, can see the message:
```
2019-12-01T08:13:03.909097Z 0 [Note] mysqld: ready for connections.
Version: '5.7.28-log'  socket: '/var/run/mysqld/mysqld.sock'  port: 3306  MySQL Community Server (GPL)
```

__Start a MySQL command line client:__
```
$ docker run -it --rm --name mysqlterm --link mysql --rm mysql:5.7 sh -c 'exec mysql -h"$MYSQL_PORT_3306_TCP_ADDR" -P"$MYSQL_PORT_3306_TCP_PORT" -uroot -p"$MYSQL_ENV_MYSQL_ROOT_PASSWORD"'
```
If success, will be able to access mySql command line:
```
mysql>
```
Can play around with the mysql database a bit.

__Start Kafka connect:__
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






