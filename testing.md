At the moment DearScholar offers researchers some limited, automatic (facilitated) testing capabilities.

#### I) To check if proposed code changes in ```DearScholar.php``` do not break the code
Currently, the php file that is used to let DearScholar communicate with the server can be tested with ```PhPUnit```. See this [issue](https://github.com/pmkruyen/dearscholar/issues/20) and the [PhPUnit folder](https://github.com/pmkruyen/dearscholar/tree/master/testing).

:children_crossing: An automatic version is under way.

#### II) To check if proposed code changes impact ```Cordova```'s building capabilities
[Travis CI](https://travis-ci.com/github/pmkruyen/dearscholar) is used to check whether the ```apk``` (Android) and ```ipa``` (iOS) version of DearScholar are still being built by ```Cordova``` on proposed code changes.

#### III) For the survey set up
To check whether the survey is correct set up in ```MySQL```, in line with the available _Settings and options_, researchers can run the ```testing.php``` in a local test environment.

To do so, move the [file](https://github.com/pmkruyen/dearscholar/blob/master/testing/survey-diagnostics.php) ```survey-diagnostics.php``` to the ```/app``` folder created by ```mattrayner/lamp``` during the installation of the backend server.

#### IV) For other elements
:children_crossing: It is my ambition to include better testing capabilities. Until then, there is little more than manual testing.