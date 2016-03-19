### Create mockup project


bash



    cd BASE/
    cp -r base_extra/mockupecho ../
    cd base_config
    cp settings.py.sample settings.py
edit *settings.py* and add mockupecho absoluth path to **"APPS"**


    cd ../../mockupecho
edit *\_\_init\_\_.py*, add relativ path of your module to the **"IMPORTS"**


    cd ../BASE
    ./basemanager.py