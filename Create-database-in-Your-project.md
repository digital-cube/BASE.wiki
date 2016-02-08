### Create db
* create sql file


bash


    mysql -uxxx -p xxxx db_name < sql_file
    mysql -uxxx -p xxxx db_name < ../BASE/sql/update_db.sql
* edit \_\_init\_\_.py, add db config module on **DB_CONF** variable, db config has to be named tuple:


\_\_init\_\_.py:


    DB_CONF = 'config.conffile.py'
config/conffile.py:


    from collections import namedtuple
    DbConfig = namedtuple('DbConfig', 'db, host, user, passwd, charset')
    db_config = DbConfig('db_name', 'db_host', 'db_user_name', 'db_user_password', '
