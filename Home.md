# Welcome to the Project-Two wiki!

The app for Project-Two is called **Appointa**.

## What Appointa does

From the splash page, the user can choose Patient or Doctor as their path into the app. 

### Use Cases

**What the patient can do**

* Allows patients to request an appointment with a medical office. If they wish, they can choose to have an account created for them. If so, they enter a password.

* The UI allows the patient to select from a list of services (medical disciplines) to help find the right doctor.   If they don't know they can describe their symptoms. 

* The UI lists available appointment dates and times, which may also be dependent on the doctor's availability. For simplicity sake, each appointment is scheduled for one hour.

* When the post is made, the server sends the doctor an email notification with a link to the appointment details.

* When an appointment is granted by the doctor, the patient receives an email notification verifying the appointment, with the date, location, and instructions. The user can cancel the appointment by replying to the email. They can also cancel the appointment from their account.

* After the appointment the patient receives an email summarizing the results of the visit, i.e., doctor's instructions, test results, medications, etc.

* If the patient has an account they can view their appointment results by logging in and opening the appointment.

* The patient can post a review. 

**What the doctor can do**

* Review appointment requests and reply back, confirming the patient's request or suggesting another date/time.

* During or after the appointment, the doctor can enter instructions to the patient, such as a return visit date, medications, and comments, and post it. The server sends an email to the patient with the appointment summary and results. 

* The doctor can update the appointment at any time, which also results in an email notification to the patient. For example, the doctor may receive test results to share and ask that the patient return for another visit.

* The doctor can view all (their) patients and select one to view their appointment history, and open one to view its details (as above).


## NPM Modules ##

### Dependencies ###

`"license": "ISC",`
  `"dependencies": {`
    `"dotenv": "^8.0.0",`
    `"express": "^4.17.0",`
    `"express-handlebars": "^3.1.0",`
    `"mysql2": "^1.6.5",`
    `"nodemailer": "^6.3.1",`
    `"sequelize": "^5.8.6"`
  `},`

### DevDependencies ###

`  "devDependencies": {`
    `"chai": "^4.2.0",`
    `"chai-http": "^4.3.0",`
    `"cross-env": "^5.2.0",`
    `"eslint": "^5.16.0",`
    `"eslint-config-prettier": "^4.3.0",`
    `"mocha": "^6.1.4",`
    `"prettier": "^1.17.1"`
  `}`

## Database ##

**Connection Setup**

The project MySQL database is stored in the Heroku db environment as an add-on, called JawsDB. The project template given to us already has a **config.js** file in the models folder set to connect to it through an environment variable: 

`  "production": {`
    `"use_env_variable": "JAWSDB_URL",`
    `"dialect": "mysql"`
  `}`

Code in the models/**index.js** file assigns production db, which is exported for the model (table) files to access.

`var env = process.env.NODE_ENV || "development";`
`var config = require(__dirname + "/../config/config.json")[env];`
`db = {};`

To setup a connection to JawsDB from your local environment, use the following Workbench connection settings:

`Database: xzjt9tep1d8f63ht`

`Host: ysp9sse09kl0tzxj.cbetxkdyhwsb.us-east-1.rds.amazonaws.com`

`Username: rwws07fkej9ltrho `

`Password: eeujig8l5xl0il28`

`Port: 3306`


### Database schema ###

(TK)

### Model files ###

* appointment.js
* discipline.js
* doctor.js
* patient.js
* review.js


## Views ##

(TK)

## Routes ##

(TK)

## Javascript ##

(TK)

## Style Guidelines ##

#### Handlebar layouts ####

(TK)

#### CSS Features ####

(TK)

#### Images, Icons, Glyphs ####

(TK)