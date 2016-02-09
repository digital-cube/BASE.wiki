### Test application

* create test db:

bash

    cd path_to/BASE
    scripts/make_test_db.py testdb testuser testpwd -r sequencers # get help from script by starting it without arguments
    ./basemanager.py [appname] -t
