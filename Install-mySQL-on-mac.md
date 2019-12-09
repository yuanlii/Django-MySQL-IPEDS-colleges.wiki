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

## Create new users
```
mysql> CREATE USER 'newuser'@'localhost' IDENTIFIED BY 'password';
```
e.g.,
```
mysql> create user 'liyuan'@'localhost' identified by '12345';
```

then grant privileges to user:
```
mysql> GRANT ALL PRIVILEGES ON * . * TO 'newuser'@'localhost';
```
- The asterisks in this command refer to the database and table (respectively) 

last step is to flush privileges:
```
mysql> FLUSH PRIVILEGES;
```

connect back to mySQL with the newly created user:
```
mysql> quit
```
```
$ mysql -u [username] -p
```
*need to enter the pw

*More database operation related to users, check this post([How To Create a New User and Grant Permissions in MySQL](https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql))

## install `DBeaver`
- [installation link](https://dbeaver.io/download/)


