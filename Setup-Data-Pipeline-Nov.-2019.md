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

## Set up Kafka
- First need to install the Java Development Kit (JDK) - [link](http://www.oracle.com/technetwork/java/javase/downloads/index.html)

- Then download the latest version of kafka - [link](https://kafka.apache.org/downloads)
  - can choose the binary version
  - download & install the suggested mirror version

- Unpack the kafka package downloaded
```
```

