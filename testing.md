### Automatic testing

At the moment DearScholar offers researchers some limited, automatic testing capabilities. In particular, [Travis CI](https://travis-ci.com/github/pmkruyen/dearscholar) is used to check whether:
* proposed code changes in the `MySQL` databases and ```DearScholar.php``` do not break the build (using ```PhPUnit```);
* proposed code changes impact ```Cordova```'s building capabilities.

:children_crossing: Automatic testing for other coding parts are under way.

##### Notes
* Proposed code changes in the `MySQL` databases and ```DearScholar.php``` can als tested using ```PhPUnit``` on your machine. See [the PhPUnit folder]( https://github.com/pmkruyen/dearscholar/tree/master/testing/phpunit) and [travis.yml]( https://github.com/pmkruyen/dearscholar/blob/master/.travis.yml) (# _Step 1: test dearscholar.php_) for setup instructions.

### Survey diagnostics
To check whether the survey is correct set up in ```MySQL```, in line with the available _Settings and options_, researchers can run [survey-diagnostics.php](https://github.com/pmkruyen/dearscholar/blob/master/testing/survey-diagnostics.php) in the ```/app``` folder created by ```mattrayner/lamp``` during the installation of the backend server.