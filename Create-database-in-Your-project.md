### Create db
* create user in mysql

mysql

    create user 'testuser'@'localhost' identified by 'testpwd';
    grant all on testdb.* to 'testuser'@'localhost';

_related links:_<br/>
<http://dev.mysql.com/doc/refman/5.7/en/create-user.html><br/>
<https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql>

* create database in mysql

mysql

    create database testdb;

* set isolation level

mysql

    SET GLOBAL tx_isolation='READ-COMMITTED';
    SET SESSION tx_isolation='READ-COMMITTED';

* set isolation level in my.cnf:

my.cnf

    [mysqld]
    transaction-isolation = READ-COMMITTED

* restart mysql

_related links:_<br/>
<http://dev.mysql.com/doc/refman/5.7/en/create-database.html>

* create sql file

example sql_file.sql:

    DROP TABLE IF EXISTS records;
    CREATE TABLE clubs (
        id char(8) PRIMARY KEY,
        title varchar(64) NOT NULL,
        recprd_time datetime NOT NULL,
        data TEXT NOT NULL,
        INDEX (name),
        INDEX (title)
    ) ENGINE=InnoDB DEFAULT CHARSET=utf8;

_related links:_<br/>
<http://dev.mysql.com/doc/refman/5.7/en/create-table.html>

* apply dbs

bash

    mysql -utestuser -ptestpwd db_name < sql_file.sql
    mysql -utestuser -ptestpwd db_name < ../BASE/sql/update_db.sql

* edit \_\_init\_\_.py, add db config module on **DB_CONF** variable, db config has to be named tuple:

\_\_init\_\_.py:

    DB_CONF = 'appname.config.conffile.py'

config/conffile.py:

    from collections import namedtuple
    DbConfig = namedtuple('DbConfig', 'db, host, user, passwd, charset')
    db_config = DbConfig('testdb', 'localhost', 'testuser', 'testpwd', 'utf8')

