### Setup `mysql` dev environment
```
$ brew install mysql 
```
To start mysql server, use:
```
$ brew services start mysql
```
or if you don't want/need a background service you can just run:
```
$ mysql.server start
```
__Q: How to set `Path` on mySQL?__ 
Can check this [post](https://apple.stackexchange.com/questions/176786/how-to-add-mysql-to-path-variable-to-resolve-mysql-command-not-found)

__Debugging:`python manage.py runserver` error的解决方法：__
try using 
```
$ sudo /usr/local/mysql/support-files/mysql.server start 
```
=> it works in my case

more solutions can check posts:
- [Can't connect to local MySQL server through socket '/tmp/mysql.sock](https://stackoverflow.com/questions/16325607/cant-connect-to-local-mysql-server-through-socket-tmp-mysql-sock)
- [How to add MySQL to $PATH variable to resolve “mysql: command not found”?](https://apple.stackexchange.com/questions/176786/how-to-add-mysql-to-path-variable-to-resolve-mysql-command-not-found)
- [Can't connect to local MySQL server through socket '/tmp/mysql.sock](https://stackoverflow.com/questions/16325607/cant-connect-to-local-mysql-server-through-socket-tmp-mysql-sock)

#### Check database info in mySQL
show databases in mysql:
```
mysql> show databases;
```
display tables in mysql:
```
mysql> show tables;
```

## Set up Kafka dev environment on local machine
First need to install the Java Development Kit (JDK) - [link](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

Then download the latest version of kafka - [link](https://kafka.apache.org/downloads)
  - can choose the binary version
  - download & install the suggested mirror version

Unpack the kafka package downloaded:
```
> tar -xzf <kafka tarball>
> cd <new kafka directory>
```

Start Zookeeper:
```
> bin/zookeeper-server-start.sh config/zookeeper.properties
```

Start Kafka Server:
```
> bin/kafka-server-start.sh config/server.properties
```

## Create topics in Kafka
cd to the directory of kafka (downloaded and unzipped) first, then __create a new topic__ named `test`
```
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic test
Created topic test.
```

check the topic:
```
$ bin/kafka-topics.sh --list --zookeeper localhost:2181
test
```

## Use Kafka to send & receive messages
Run the producer in terminal and enter some messages:
```
> bin/kafka-console-producer.sh --broker-list localhost:9092 --topic test
message 1
hello world 
...
```

Open a new terminal, then read the message from consumer side:
```
> bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic test --from-beginning
```
Will almost display the messages in real-time after it was created, output:
```
message 1
hello world 
...
```

## Set up a multi-broker cluster
Q: 上面还是在一个broker的范畴下operate, what if 设置more than 1 broker?
multi-broker cluster的环境更接近real-world situation

*recap: 每次跑kafka, 都要先跑zoo-keeper, 再start kafka server

First cd to project directory. Create config files for each new broker:
```
> cp config/server.properties config/server-1.properties
> cp config/server.properties config/server-2.properties
```
*cp command: `$ cp #original_file_name #copy_of_original_file`

Then need to modify the config files using `vim` or `nano`:
```
nano config/server-1.properties
```
1. need to update the broker id: 
```
broker.id=1
```
2. update the `listener`:
```
listeners=PLAINTEXT://:9093
```
3. update the log directory:
```
log.dirs=/tmp/kafka-logs-1
```

`server-2.properties`同理：
```
config/server-2.properties:
    broker.id=2
    listeners=PLAINTEXT://:9094
    log.dir=/tmp/kafka-logs-2
```

*In `nano`, use `CTRL+O` to write out, then hit `ENTER`, then use `CTRL+x` to exit

After the setup, can start the two new nodes in separate terminal windows (should already have zoo keeper running):
```
> bin/kafka-server-start.sh config/server-1.properties &
...
[2019-11-29 16:41:39,457] INFO [KafkaServer id=1] started (kafka.server.KafkaServer)
```
```
> bin/kafka-server-start.sh config/server-2.properties &
...
[2019-11-29 16:42:18,393] INFO [KafkaServer id=2] started (kafka.server.KafkaServer)
```

Then Create new topic replicated to all 3 nodes:
```
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 3 --partitions 1 --topic my-replicated-topic
Created topic my-replicated-topic.
``
Check the stats of the newly-created topic using `--describe` command:
can tell there are 3 nodes running (`ReplicationFactor:3`)
```
$ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-replicated-topic                                    
Topic:my-replicated-topic       PartitionCount:1        ReplicationFactor:3     Configs:
        Topic: my-replicated-topic      Partition: 0    Leader: 0       Replicas: 0,2,1 Isr: 0,2,1
```

versus the `test` topic that we created earlier, can tell there is only 1 node running in `test` topic:
```
$ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic test               
Topic:test      PartitionCount:1        ReplicationFactor:1     Configs:
        Topic: test     Partition: 0    Leader: 0       Replicas: 0     Isr: 0
```

















