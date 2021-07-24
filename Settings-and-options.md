## Options and settings
In ```MySQL```, a series of tables need to be set up as specified in the [installation instructions](https://github.com/pmkruyen/dearscholar/wiki/Installation). The tables include variables (in the columns) and specific settings or respondents' data (in the rows). Below, these tables with all options, if applicable, are described.

*Notes*
* Some automatic testing capabilities have been written as specified in [testing](https://github.com/pmkruyen/dearscholar/wiki/testing) to check and inspect if the correct settings have been specified.

### 1) authentication table
A table with the following columns, settings are stored for a single respondent on each row:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID||
|uname | Respondent's username||
|pwd | Respondent's hashed/encrypted password||
|project | Project name||
|setup | Check if the respondent agreed to the informed consent form (see pageStructure below) *and* DearScholar is set up correctly on the respondent's device. |Should be set to 0; *if* everything goes well changes to 1.|
|q0_startdate | Date of the first measurement occasion| yyyy-mm-dd|
|q0_occasions| Number of measurement occasions|a discrete number > 0|
|q0_intervaltype| Type of measurement interval|Currently, only days (*d*) and weeks are supported (*w*), contact the main author to discuss the implementation of other options.|
|q0_interval| Time interval between measurement occasions |a discrete number > 0|

*Notes* 
* ⚠️ If you change settings during a project, adapt the routing structure, reformulate questions, etc., for each respondent, the 'setup column' in this table should be reset to 0 in order to let DearScholar update on each device, which will happen when respondents log in to DearScholar. Alternatively, you can ask respondents to reset DearScholar in the app (in the ```instellingen``` tab).

### 2) registration table
An *empty* table with the following columns:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID||
|project | Project name||
|uname | Respondent's username||
|token | Respondent's device ID (token) as supplied by Apple or Android on device registration||

*Notes*
* This table is required to register the device IDs (tokens) in order to send push notifications, settings are stored for a single respondent on each row. Because of security issues, push notification files and configurations are excluded from this public repository. Contact the main author if you want to contribute to enhance the push notification capabilities of DearScholar.

### 3) pinStructure table
An *empty* table with the following columns:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID||
|uname | Respondent's username||
|pin | Respondent's hashed/encrypted 4-digit PIN||
|code | NULL||

*Notes*
* On devices that do not support Touch ID of Face Recognition, respondents are asked to choose a 4-digit PIN code on first login to DearScholar, which should be entered at each login attempt. What happens in case respondents forget their PIN code? The preferred route is that they contact the project leader to ask to reset their PIN code. To do so, you change the 'code column' for that respondent to REVOKE. When the respondent tries to log in after you revoked the PIN code, (s)he is asked to choose a new 4-digit PIN code.

### 4) surveyStructure table
A table with the following columns and only a single row:

| Column name | Content | Options |
|:---------|:---------|:---------|
|consent | Content for the informed consent form||
|manual | Content for the manual included in the app||
|contactname | Name of the contact person (e.g., researcher) to be shown in the app (e.g., warning messages)||
|contactemail | Name of the contact person (e.g., researcher) to be shown in the settings page of the app||

*Notes*
* Html markup language can be used, for example, to include headings, paragraphs, and bold fonts (i.e., in the informed consent form or manual). 

### 5) moduleStructure table
A table with the following columns:

| Column name | Content | Options |
|:---------|:---------|:---------|
|module0 | Module id|*A*, *B*, *C*, or *D*, ...|
|name | Name of the module to be displayed on the module page||
|page | Location of the module|*S* (module to be displayed on the regular survey page) or *A* (module to be displayed on the additional, optional *adhoc* survey page)|
|mandatory |Type of module|*1* (Mandatory module) or *0* (Optional module)|
|image | Module icon|e.g., *icons8-innovation-64.png*|
|imageleft | Location of the icon in % from the left|e.g., *25%*|
|imagetop | Location of the icon in % from the top|e.g., *45%*|

*Notes*
* A limited number of [icon images](https://github.com/pmkruyen/dearscholar/tree/master/App/www/img) are currently available. These icons are provided by [Icons8](https://icons8.com/), collection Cute Outline, Business. Icons are reduced to 70% of their original size.
* When there are optional modules set, a link to 'Optional modules' is added to the menu.

### 6) pageStructure table
A table with the following columns, each row represents a separate survey page in one of the modules:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID||
|module1 | ID of the module in which the page should be displayed| Consult the module0 column in the moduleStructure table (i.e. *A*, *B*, *C*, or *D*, ...)|
|classp | Set the first page in the module | Use *'tab tab-active'* for the first survey page in a module, for the other survey pages in the module use *'tab'*|
|idp | Unique survey page ID|  |
|header | Survey page header| Header to be displayed on the page |
|backbuttontid | Back button id| If *questionID=Value* is chosen, the *Value* of the back button is registered on click (e.g., to be used in case of binary questions), *works only if* 'backbuttononclick' below is correctly formatted.|
|backbuttontext | Text to be displayed on the back button|  |
|backbuttononclick | To be used for event listeners| Normally left empty, but if *click* is chosen, the value of back button is registered on click, *works only if* backbuttontid above is correctly formatted.|
|backbuttonhref | Link of the backbutton| If the backbutton is clicked, navigate to another page, for navigation to other pages in the module, use the format #idp (see the column idp)|
|nextbuttonid | Next button id| See backbuttontid|
|nextbuttontext | Text to be displayed on the next button|See backbuttontext|
|nextbuttononclick | To be used for event listeners|See backbuttononclick, *moreover* if *upload* is used, the data is sent to the server, and--on success--the module is closed and marked as completed, should (only) be used on the last page in the module obviously.
|nextbuttonhref | Link of the backbutton|See backbuttonhref|

### 7) questionTable table
A table with the following columns, each row represents a separate survey question:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID| |
|module2 | ID of the module in which the question should be included|Consult the module0 column in the moduleStructure table (i.e. *A*, *B*, *C*, or *D*, ...)|
|tab | ID of the survey page on which the question should be displayed |See idp of the pageStructure table.|
|idq | Unique page ID|  |
|type | Question type| On of the following *YN* (binary [Yes/No] question), *OQ* (Open Question), *MC* (Multiple Choice Question, or *SL* (Slider Question, currently supports only range sliders on a continuous scale from 0 to 100).|
|question | Question text|  |
|categories | For *MC*, A JSON-string containing values and labels for all answer categories |{"TD":"Totally disagree", "DI":"Disagree", "NE":"Neutral","AG":"Agree","TA":"Totally agree"}  |
|footer | Optional question footer text |  |
|mandatory | Optional argument ("MAN") to activate the 'mandatory' validation (i.e., respondents can only continue to the next page when this question has been answered), works only for *OQ* and *MC* questions |MAN = mandatory|

*Notes*
* Html markup language can be used, for example, to include headings, paragraphs, and bold fonts (i.e., in the question text). 

### 8) messages table
This is an optional table to be used for sending in-app messages. A table with the following columns, each row to be used to specify a message for a specific respondent:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID| |
|uname | Respondent' username|
|timestamp | Date and time the message is written. |yyyy-mm-dd hh-mm-ss|
|message | Message content|  |
|seen | Check if the respondent has seen, that is 'clicked' the message. |Should be set to 0; *if* the respondent has seen the message, changes to 1.|

*Notes*
* Html markup language can be used, for example, to include headings, paragraphs, and bold fonts (i.e., in the message content).

### 9-..) response tables
Lastly, a series of empty response tables in which respondents' data is stored, one table for each module. Each of these tables has the following columns, each row represents a separate response entry:

| Column name | Content | Options |
|:---------|:---------|:---------|
|id | Unique row ID||
|uname | Respondent' username ||
|timestamp | Date and time on which the respondent uploaded the answers ||
|surveydate | Date and time of the measurement occasion ||
|... | One separate column for each question in which the data is stored ||

*Notes*

* Why store both "timestamp" and "surveydate"? Respondents are asked to fill out a question module on a specific measurement occasion or survey date (date and time) as displayed in the measurement schedule. To check if respondents indeed completed the question module on the required survey date (or somewhat later), the timestamp is useful.
