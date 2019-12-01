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
```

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

## Test fault-tolerance in Kafka
create a new `producer`, and sent some messages to it:
```
$ bin/kafka-console-producer.sh --broker-list localhost:9092 --topic my-replicated-topic
my test message 1
my test message 2
^C
```

Then run `consumer` endpoint at `my-replicated-topic`:

```
$ bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --from-beginning --topic my-replicated-topic
my test message 1
my test message 2
```

The `consumer` messages will be updated in real time once the messages in `producer` are created.

In order to kill broker 1, we first need to fetch info of `server-1.properties`:
```
$ ps aux | grep server-1.properties
```

output looks like:
```
yuanli           82121   0.0  0.0  4268296    648 s010  R+
...
```
in which the `82121` is the process id that are associated to this server (unique id)

Use `kill -9 #process id` to kill the process, e.g,
```
$ kill -9 82121
```

Check which node is the leader for our topic now:

```
$ bin/kafka-topics.sh --describe --zookeeper localhost:2181 --topic my-replicated-topic
```

in my case, partition 0 seems to be the leader of our topic now (`Leader:0`)

```
Topic:my-replicated-topic       PartitionCount:1        ReplicationFactor:3     Configs:
        Topic: my-replicated-topic      Partition: 0    Leader: 0       Replicas: 0,2,1 Isr: 0,2
```

Then try reading the messages again:

```
> bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --from-beginning --topic my-replicated-topic
...
my test message 1
my test message 2
^C
```

=> 说明虽然broker 1 has been killed, all the messages will be preserved and can be accessed via the other brokers
=> Kafka has good performance on fault-tolerance!

*延伸：
Q: How to list all available Kafka brokers in a cluster?
The following command can do this!

```
$ ./bin/zookeeper-shell.sh localhost:2181 ls /brokers/ids
```

output looks like:

```
Connecting to localhost:2181

WATCHER::

WatchedEvent state:SyncConnected type:None path:null
[0, 2]
```

in my case, there are two brokers (id=0 and 2) in the cluster => meaning broker id =1 has been deleted

## Import and Export data via kafka
So far: 只是通过terminal来send & receive data, 但实际情况往往是需要import data 从data sources

Create a new file for testing purposed:
```
$ echo -e "foo\nbar" > test.txt
```

this will write `foo` and `bar` in a new file named `test.txt`

Setup connector in standalone mode, pass in connection properties config, then file connection config, then file sync config (serialization). all configs here ship w/ Kafka and act as templates: [Start `connector`]

```
$ bin/connect-standalone.sh config/connect-standalone.properties config/connect-file-source.properties config/connect-file-sink.properties
```

This will create a `test.sink.txt` file in the kafka directory:

```
~/Downloads/kafka_2.12-2.3.1
$ ls
LICENSE       NOTICE        bin           config        libs          logs          site-docs     test.sink.txt test.txt
```
=> 相当于read data from `test.txt` file, and output the data to `test.sink.txt` file


To see the data in the consumer run the following:

```
$ bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic connect-test --from-beginning
{"schema":{"type":"string","optional":false},"payload":"foo"}
{"schema":{"type":"string","optional":false},"payload":"bar"}
```

Open another terminal, and add a new line to the `test.txt` file:

```
$ echo "Another line" >> test.txt
```

`test.txt` file currently looks like:

```
foo
bar
Another line
Hello World.
```

Back to previous terminal, output:
```
$ bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic connect-test --from-beginning
{"schema":{"type":"string","optional":false},"payload":"foo"}
{"schema":{"type":"string","optional":false},"payload":"bar"}
{"schema":{"type":"string","optional":false},"payload":"Another line"}
{"schema":{"type":"string","optional":false},"payload":"Hello world."}
```
=> Again, `consumer` will update in real-time as we modified the `test.txt` file | super cool!!

小结：connector 连接kafka和source file (in this case `test.txt` file), kafka will listen to any changes in the source file (`producer`), and can output another file (`test.sink.txt` in this case), meaning that it also connects to a `consumer`. 功能十分强大！


## Stream data processing
First, create a new topic named `stream-files-input`:
```
$ bin/kafka-topics.sh --create --zookeeper localhost:2181 --replication-factor 1 --partitions 1 --topic stream-files-inputCreated topic stream-files-input.
```

Next step is to send some data to the topic:
```
$ bin/kafka-console-producer.sh --broker-list localhost:9092 --topic streams-file-input < file-input.txt 
```

Run wordCount application using the demo on official website:  *somehow failed
```
# Run WordCount application, this will terminate after a few seconds
$ bin/kafka-run-class.sh org.apache.kafka.streams.examples.wordcount.WordCountDemo
```

Inspect the output by reading from the topic where the data was written    *somehow failed
Use the built-in String and Long deserializers
```
$ bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 \
            --topic streams-wordcount-output \
            --from-beginning \
            --formatter kafka.tools.DefaultMessageFormatter \
            --property print.key=true \
            --property print.value=true \
            --property key.deserializer=org.apache.kafka.common.serialization.StringDeserializer \
            --property value.deserializer=org.apache.kafka.common.serialization.LongDeserializer

# Output should look like the following
all     1
lead    1
to      1
hello   1
streams 2
join    1
kafka   3
summit  1
```

## Major vendor of Kafka
- Cloudera
- HortonWorks
- AWS Kinesis => under EC2
  - no need to set up server
- Confluent 
  - community version vs. enterprise version
  - has multiple connectors  可以连接多样的data sources & applications


推荐课程:
Analyzing Big Data with Hive


























