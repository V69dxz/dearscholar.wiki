## Installation folder
This folder contains files needed for setting up the local test environment as specified in the [installation instructions](https://github.com/pmkruyen/dearscholar/wiki/Installation).

## App folder and Android26 folder
Researchers and (potential) contributors who want to know what happens under DearScholar's hood, can also browse the ```\app folder``` (: Android >= 9.0 and iOS) and ```\Android26 folder``` (: Android 8.0 and 8.5). These versions slightly deviate because of platform specific settings. Help in integrating these versions is welcome. 

### config.xml
This file is used by ```Cordova``` to compile the app correctly, and contains:
* meta-data about the app;
* general settings;
* settings for iOS;
* settings for Android;

### www-folder
This folder contains the source code of the app.
```bash
|_css
  |_dearscholar.css       (general css settings)
  |_framework7-icons.css* (Framework7 icons)
|_fonts*        (folder contains Framework7 fonts)
|_img           (DearScholar icons, all icons are derived from, and licenced by Icons8, https://icons8.com/)
|_lib
  |_framework7* (folder contains all Framework7 files by Vladimir Kharlampidi and his team)
|_js
  |_jquery-3.4.1.min.js*  (jquery functions)
  |_moments.js*           (functions used to render and display measurement dates in the measurement schedule)
  |_dearscholar.js        (all javascript functions)
|_about.html        (app page containing credits)
|_index.html        (app page containing the login screen, panel with links, all pop-up windows)
|_manual.html       (app page containing the manual for respondents)
|_messages.html     (app page containing the messages page)
|_module.html       (app page in which the survey pages and questions are rendered)
|_schedule.html     (app page in which the measurement schedule is rendered)
|_settings.html     (app page containing the settings for respondents)
|_survey.html       (app page in which the icons and links to the mandatory survey modules are rendered)
|_surveyadhoc.html  (app page in which the icons and links to the optional survey modules are rendered)
```
Files and folders that are market with an * consist of third-party code, and should not be modified. The files containing the settings and functions to enable push notifications (```google-services.json``` and ```push.js```) are excluded from this public repository. A mock ```google-services.json``` is included in the ```\installation folder```.

### res-folder
This folder contains the app's icons and splash screens needed for both Android and iOS.

### icon.png
A low-quality icon of the app for internal use only.

### What about the push-notification files?
Because of security issues, these files and configurations are excluded from this public repository. Contact the main author if you want to contribute to enhance the push notification capabilities of DearScholar.

## Structure of ```/app/www/js/dearscholar.js```, the heart of the DearScholar
1) **Framework7 functions**
* General app settings;
* Configurations for each app page (in particular router functions and event listeners that activate the functions described below). 
2) **general event listeners**
* General functions for the login screen and survey screens. For Android devices, set the 'back button' as 'back button'. 
3) **login functions**
* When a respondent does not interact with DearScholar within 5.5 minutes, log out (i.e., navigate to the login screen);
* When a respondent tries to log in with Touch ID, Face Recognition, or PIN code, check the respondent's credentials;
* When a respondent's device does not support Touch ID or Face Recognition, ask the respondent to choose a PIN code;
* When a respondent tries to log in for the first time, show the informed consent form, and only proceed to the homepage (measurement schedule) when the respondent accepts the informed consent form.  
4) **database functions**
* When a respondent logs in for the first time successfully, retrieve the four survey tables (i.e., surveyStructure, moduleStructure, pageStructure, and questionTable) from the server and set up these tables on the respondent's device using sqlite. Also, set up a table in which respondent's answers are stored and a table in which DearScholar registers when a mandatory module has been completed locally.
5) **navigation functions**
* When a respondent navigates to the homepage (measurement schedule), render the measurement schedule, and mark a measurement occasion as completed when all mandatory modules have been completed for that measurement occasion;
* When a respondent opens the app for the first time, show the informed consent form;
* When a respondent navigates to the manual page, inject the manual.
6) **survey functions**
* When a respondent navigates to the survey page, render the page layout (i.e. the module icons) and color icons *if* the answers have been filled out previously.
7) **module functions**
* When a respondent opens a module, render the page structure, questions (items), and inject the answers *if* the answers have been filled out previously from the data stored in the sqlite tables.
8) **save functions**
* When a question is completed and a button is pushed, save the answer in DearScholar;
* When a module is completed for a particular surveydate, mark de module as completed; and
* When a module is completed for a particular surveydate, send the data to the server.
9) **message functions**
* When a respondent navigates to the homepage (measurement schedule), check for new messages;
* When a respondent navigates to the messages page, populate the messages page; and 
* When a new message has been read by the respondent (i.e. is 'clicked' on), let the server know when a message has been seen by the respondent.
10) **miscellaneous functions**
* Functions to render the content of the consent page and the manual.

