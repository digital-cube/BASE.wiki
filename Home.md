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
    pyp3.5 install -r requirements
* make log dir:


bash (as root)


    mkdir /var/log/base
    chown -R user.user /var/log/base
### Create mockup project


bash



    cp -r base_extra/mockupecho ../
    cd base_config
    cp settings.py.sample settings.py
edit *settings.py* and add mockupecho absoluth path to **"APPS"**


    cd ../../mockupecho
edit *\_\_init\_\_.py*, add relativ path of your module to the **"IMPORTS"**


    cd ../BASE
    ./basemanager.py

### [Create db](https://github.com/digital-cube/BASE/wiki/Create-database-in-Your-project)
