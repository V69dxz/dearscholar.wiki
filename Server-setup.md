Dearscholar runs on an ```Apache webserver (version 2.4.29)``` with ```MySQL (5.7.30)```, ```PHP (version 7.4.6)```, and ```phpMyAdmin (version 5.0.2)``` as front panel for researchers. For testing, a local Docker container can be used. 

#### I) Install ```Docker```
See [Docker](https://www.docker.com/).

#### II) Install ```mattrayner/lamp```
The nice thing about [Docker-LAMP](https://github.com/mattrayner/docker-lamp) is that is creates a persistent MySQL database folder (in ```/mysql``` ) and file folder (in ```/app```) at first run (i.e., you can start and stop the testing environment as many times as you like without losing data).

```docker run -i -t -p "80:80" -v ${PWD}/app:/app -v ${PWD}/mysql:/var/lib/mysql mattrayner/lamp:latest-1804```
 
##### Notes
⚠️ Do not install ```mattrayner/lamp``` in the cloned ```DearScholar folder```, because you will get into troubles with the ```app folder``` in the ```DearScholar folder```.



In these installation instructions, I describe the steps for setting up such a local Docker container based on the [Docker-LAMP](https://github.com/mattrayner/docker-lamp) image. The nice thing about this image is that it creates a persistent MySQL database folder (in ```/mysql``` ) and file folder (in ```/app```)  on your harddrive at first run. Hence, you  need to perform the following steps only once 
After installing [Docker](https://www.docker.com/products/docker-desktop) on your device, open the terminal (command line) and run the Docker container with:

   
When everything went well, a password is generated (being displayed in the terminal). Save this password for later use.

Open ```localhost/phpmyadmin``` in your browser, you can now access your phpMyAdmin panel with ```admin``` and the generated password. Note that, when you visit ```localhost```, an error message will be displayed, because the (```/app```) folder is empty. 

*Note*. The webserver used for the official deployed version of DearScholar has additional security measures implemented. These measures have yet to be included in this Docker image.