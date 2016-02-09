# BASE Api

## Ubuntu installation
* requirements:
  * python => 3.5
  * mysql

* installation:


in bash:


    sudo add-apt-repository ppa:fkrull/deadsnakes`
    sudo apt-get update
    sudo apt-get install python3.5
    apt-get install build-essential python3.5-dev mysql-server libmysqlclient-dev git libffi-dev
    cd /usr/bin/
    ln -sf python3.5 python3
    ln -sf python3.5m pytnon3m
    cd
    wget https://bootstrap.pypa.io/get-pip.py
    python3.5 get-pip.py
    
* checkout BASE project


in bash


    cd
    mkdir projects
    cd projects
    git clone https://github.com/digital-cube/BASE.git
    cd BASE
    pyp3.5 install -r requirements.txt # pip3.5 or pip3 or just pip
* make log dir:


bash (as root)


    mkdir /var/log/base
    chown -R user.user /var/log/base
* [Create mockup project](https://github.com/digital-cube/BASE/wiki/Create-mockup-project)
* [Create db](https://github.com/digital-cube/BASE/wiki/Create-database-in-Your-project)
* [Run tests](https://github.com/digital-cube/BASE/wiki/Test-applications)