### Test application

* create tests in application:

bash

    cd path_to_Your_app
in \_\_init\_\_.py add __TESTS__ variable with test module (e.g. _TESTS = 'test_module'_)<br/>
test moudule example (has to have "tests_included" list of test functions):

    tests_included = [
        'echo_test',
    ]
    
    prefix = 'api'
    
    def echo_test(svc_port):
        import echo
            test(svc_port, echo.location, 'GET', None, {}, 200, {})

    # test(svc_port, location, http_method, authorization_token, data_map, http_status_expected, expected_data_map, expected_results_types[option], warning_level[option])

* create test db:

bash

    cd path_to/BASE
    scripts/make_test_db.py testdb testuser testpwd -r sequencers # get help from script by starting it without arguments
    ./basemanager.py [appname] -t

_related links:_<br/>
* [Create database in Your project](https://github.com/digital-cube/BASE/wiki/Create-database-in-Your-project)