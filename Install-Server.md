Dearscholar runs on an ```Apache webserver (version 2.4.29)``` with ```MySQL (5.7.30)```, ```PHP (version 7.4.6)```, and ```phpMyAdmin (version 5.0.2)``` as front panel for researchers. For testing, a local Docker container can be used. 

### Automatic installation
Run the following commands in the project folder (assuming you have ```Docker``` installed and started on your machine): 

`docker build -t dearscholar:dev -f Dockerfile .`

`docker run -ti --rm --name dearscholar -p "80:80" -p "3306:3306" dearscholar:dev`

### Manual installation

#### I) Install ```Docker```
See [Docker](https://www.docker.com/). Don't forget to start ```Docker``` before continuing.

#### II) Install ```mattrayner/lamp```
The nice thing about [Docker-LAMP](https://github.com/mattrayner/docker-lamp) is that is creates a persistent MySQL database folder (in ```/mysql```) and file folder (in ```/app```) at first run (i.e., you can start and stop the testing environment as many times as you like without losing data).

```docker run -i -t -p "80:80" -p "3306:3306" -v ${PWD}/app:/app -v ${PWD}/mysql:/var/lib/mysql mattrayner/lamp:latest-1804```

The ```mysql``` admin password is shown in the terminal, right after ```-p```, e.g., ```-p123testpass```. 

##### Notes
* The official DearScholar has additional security measures implemented. These measures have yet to be included in this Docker image.

#### III) Check ```phpMyAdmin```
Open ```localhost/phpmyadmin``` in your browser to verify if the Docker image runs as expected.

#### IV) Put ```dearscholar.php``` in the ```/app folder```
To let DearScholar communicate with the MySQL tables, move the [file](https://github.com/pmkruyen/dearscholar/blob/master/dearscholar.php) ```dearscholar.php``` to the ```/app``` folder created by ```mattrayner/lamp```

⚠️ Be aware that ```/app``` folder created by ```mattrayner/lamp``` is not the ```/app``` folder of DearScholar.

##### Notes
* In production, ```dearscholar.php``` likely needs to be put in the ```var/www/html``` folder . Set ```var locationPhP``` in ```/app/www/js/dearscholar.js``` accordingly.
 

