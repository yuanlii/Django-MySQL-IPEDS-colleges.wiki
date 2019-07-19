### Set up virtual environment

Install virtual environment:
```
$ pip3 install virtualenv
```
activate virtualenv:
```
$ source venv/bin/activate
(venv) $
```
__WhiteNoise__:
Radically simplified static file serving for Python web apps

With a couple of lines of config WhiteNoise allows your web app to serve its own static files, making it a self-contained unit that can be deployed anywhere without relying on nginx, Amazon S3 or any other external service. (Especially useful on Heroku, OpenShift and other PaaS providers.)

- add this line to your settings.py:
```
STATICFILES_STORAGE = 'whitenoise.storage.CompressedManifestStaticFilesStorage'
```
### Migrate database from MySQL to PostgreSQL
First step is to enter Postgre shell locally, then you are able to launch pgAdmin (PostgreSQL UI). Inside pgAdmin, you will be able to manage your database, e.g., delete database, manage tables, etc.

For example, I am using my user name to enter PostgreSQL shell (can refer [post](https://github.com/yuanlii/Postgre-project/wiki/PostgreSQL-Setup))
```
$ psql postgres -U liyuan
```

command used to enter mySQL shell:
```
$ mysql -uliyuan
```

MySQL shell 记录：
```
mysql> CREATE USER 'pgloader_my'@'localhost' IDENTIFIED BY 'password' REQUIRE SSL;
Query OK, 0 rows affected (0.07 sec)
```

command to list all users in mySQL:
```
mysql> SELECT User, Host from mysql.user;
```