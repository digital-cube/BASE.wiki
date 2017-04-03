# BASE Api

## Ubuntu installation
* requirements:
  * python => 3.5
  * mysql

* installation:

if there is no python3.5 (or higher):
```bash
sudo add-apt-repository ppa:fkrull/deadsnakes
sudo apt-get update
sudo apt-get install python3.5
cd /usr/bin/
sudo ln -sf python3.5 python3
sudo ln -sf python3.5m pytnon3m
cd
```

in bash:

```bash
# if you have python>=3.5, then
sudo apt-get install build-essential python3-dev mysql-server libmysqlclient-dev git libffi-dev python3-gdbm
# if you have python3.5 with other versions of python (aka 3.4), then
sudo apt-get install build-essential python3.5-dev mysql-server libmysqlclient-dev git libffi-dev python3.5-gdbm
#
wget https://bootstrap.pypa.io/get-pip.py
sudo python3.5 get-pip.py
```

- install redis
- install redis for python

in bash:


    sudo apt-get install build-essential tcl
    curl -O http://download.redis.io/redis-stable.tar.gz
    tar xzvf redis-stable.tar.gz
    cd redis-stable
    make
    cd src
    make install
    pip3 install redis
    apt-get install libmysqlclient-dev


* checkout BASE project


in bash


    cd
    mkdir projects
    cd projects
    git clone https://github.com/digital-cube/BASE.git
    cd BASE
    sudo pip3.5 install -r requirements.txt # pip3.5 or pip3 or just pip
* make log dir:


bash


    sudo mkdir /var/log/base
    sudo chown -R user.user /var/log/base
* [Create mockup project](https://github.com/digital-cube/BASE/wiki/Create-mockup-project)
* [Create db](https://github.com/digital-cube/BASE/wiki/Create-database-in-Your-project)
* [Run tests](https://github.com/digital-cube/BASE/wiki/Test-applications)
