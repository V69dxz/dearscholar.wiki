### Automatic testing

At the moment DearScholar offers researchers some limited, automatic (facilitated) testing capabilities. That is, [Travis CI](https://travis-ci.com/github/pmkruyen/dearscholar) is used to check whether:
* proposed code changes in ```DearScholar.php``` do not break the code (using ```PhPUnit```);
* proposed code changes impact ```Cordova```'s building capabilities.

:children_crossing: Automatic testing for other parts are under way.

##### Notes.
* ```DearScholar.php``` can als tested on your machine using ```PhPUnit``` ([see the PhPUnit folder] (https://github.com/pmkruyen/dearscholar/tree/master/testing/PhPUnit).

### Survey diagnostics
To check whether the survey is correct set up in ```MySQL```, in line with the available _Settings and options_, researchers can run [survey-diagnostics.php](https://github.com/pmkruyen/dearscholar/blob/master/testing/survey-diagnostics.php) in the ```/app``` folder created by ```mattrayner/lamp``` during the installation of the backend server.