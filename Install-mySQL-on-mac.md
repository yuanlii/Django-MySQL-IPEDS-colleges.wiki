## Using `homebrew`
```
$ brew install mysql
```
start mySQL server:
```
$ mysql.server start
Starting MySQL
.. SUCCESS!
```
similarly, stop mySQL server:
```
$ mysql.server stop
```

connect to mySQL shell:
```
$ mysql -uroot
mysql>
```
exit shell:
```
mysql> exit;
```

list existing users:
```
mysql> select * from mysql.user;
```
