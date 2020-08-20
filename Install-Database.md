### Automatic installation
Run the following command in the project folder (assuming you have ```Docker``` installed on your machine): 

`docker run -ti --rm --name dearscholar -p "80:80" -p "3306:3306" dearscholar:dev`

### Manual installation

### I) `MySQL` setup - part 1
After setting up the Apache webserver (as specified on the [Server Installation page](https://github.com/pmkruyen/dearscholar/wiki/Install-Server)) at least two databases need to be set up in `MySQL`: one database called ```respondents``` for managing the respondents and registering the device IDs (tokens) in order to send push notifications (i.e., the authentication and registration table) *and* a separate database for each project (with all the other tables) to make it possible to run multiple research projects simultaneously using a single production environment. The tables include variables (in the columns) and specific settings or respondents' data (in the rows). Details about these tables with all options are provided on the [Settings and options page](https://github.com/pmkruyen/dearscholar/wiki/Settings-and-options).

The MySQL database initialisation code for the database, all tables, and the suggested user rights can be found in the [mysql](https://github.com/pmkruyen/dearscholar/blob/master/mysql) file. 

To set up these databases in the local testing environment, get the ID of the launched Apache container (as specified on the [Server Installation page](https://github.com/pmkruyen/dearscholar/wiki/Install-Server) by running ```docker ps``` in a new terminal window. Next, run the below command replacing CONTAINER_ID with the obtained ID:

   ```docker exec -it CONTAINER_ID bash -l```

You are now in the (virtual) terminal of the Apache webserver. In this terminal, run```mysql``` to open MySQL. Execute all lines of code from Part 1 of the [mysql](https://github.com/pmkruyen/dearscholar/blob/master/mysql-part1.sql) file to create the ```respondents``` database and a ```project``` database with all tables (except the response tables). Alternatively, you can run this code using the ```SQL``` tab in phpMyAdmin. 

Refresh phpMyAdmin in your browser to check if the two databases and the (empty) tables are created. Exit MySQL by running ```exit;``` in the terminal. 

### II) MySQL setup - part 2
Populate both databases for a sample study. To do so, we first insert usernames, hashed passwords, and the project settings for five mock respondents in the authentication table (in the ```respondents``` database).

Open the file [samplestudy-part1.php](https://github.com/pmkruyen/dearscholar/blob/master/samplestudy-part1.php) in a text editor and amend the ```$MyPassword``` variable using the MySQL admin password that was generated at first run of the Docker container.

In the (virtual) terminal of the Apache webserver, run```php -a``` to open the interactive mode of PHP and execute all lines of code from the amended ```samplestudy-part1.php``` code. Exit the interactive mode by running ```exit``` in the terminal. 

Refresh phpMyAdmin in your browser. When everything went well, the authentication table is populated with the sample data.

*Note*. When generating (random) usernames and passwords yourself, avoid using question marks (?) and ampersands (&). For production, you can load usernames and passwords from a csv file, and hash those passwords, using the lines of code at the top of the samplestudy-part1.php code.

### III) MySQL setup - part 3
In phpMyAdmin, navigate to the ```project``` database; head to the ```import``` tab; and import [samplestudy-part2.sql](https://github.com/pmkruyen/dearscholar/blob/master/samplestudy-part2.sql) to populate the ```project``` tables with sample survey pages, questions, and other survey settings.

Next, create the response tables in the ```project``` database and set up the appropriate user rights for all tables to individual researchers and the DearScholar app by running all lines of code from Part 2 of the [mysql](https://github.com/pmkruyen/dearscholar/blob/master/mysql) file. As you will see, the question ids (see column ```idq``` in the questionTable table) have been inserted as column names in the response tables.

*Note*. For testing, you actually do not need to set user rights for individual researchers. For production, it is advised to generate random login credentials for `MySQL`. 
