# Welcome to the Project-Two wiki!

The app for Project-Two is called **Appointa**.

## What Appointa does

### Use Cases

**What the patient can do**

From the splash page, the user selects Patient or Doctor as their entry into the app.

PATIENT ENTRY
1. in the next page the patient either signs in or creates an account
2. if they choose to create an account a form appears:
   1. they enter patient account information
   2. when submitted, the sign-in page loads again
3. after signing in the server loads the patient dashboard page
4. the dashboard allows the patient to:
   1. view a list of previous appointments:
      1. the patient can click on an appointment to view the details.
   2. request an appointment:
      1. a form appears to be filled out
      2. when submitted, the server responds with a list of available appointment dates and times
      3. the user selects the date/time they prefer and submit their choice
      4. when posted, the server response is to push notification emails to the doctor and the patient.
   3. view/edit their account profile:
      1. after editing, the patient clicks the submit button to update the database.
 
DOCTOR ENTRY
1. in the next page the doctor either signs in or creates an account
2. if they choose to create an account a form appears:
   1. they enter doctor account information
   2. when submitted, the sign-in page loads again
3. after signing in the server loads the doctor dashboard page
4. the dashboard allows the doctor to:
   1. view a list of appointments:
      1. the doctor can select an appointment to view/edit
   2. view a list of patients:
      1. the doctor can view a history of the patient's appointments
   3. view/edit their account profile:
      1. when finished editing, a submit button updates the database.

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

_Note: Associations will auto-generate foreignKey columns during Sync_

**Appointments**

Columns:
* ID (generated during Sync)
* appointment_date DATE
* appointment_time TIME
* purpose_of_visit STRING
* doctor_email_response STRING
* symptoms STRING
* examination STRING
* test_results STRING
* diagnosis STRING
* medications STRING
* treatment_plan STRING
* forward_to_billing BOOLEAN
* comments
* createdAt DATE (generated during Sync)
* updatedAt DATE (generated during Sync)

Associations: 
* Appointment.belongsTo.Patient
* Appointment.belongsTo.Doctor

**Patients**
* ID (generated during Sync)
* firstname STRING
* lastname STRING
* email STRING
* phone STRING
* address
* city
* state
* zip
* username STRING
* password STRING
* account_id INTEGER
* insurance_provider STRING
* insurance_group_id STRING
* createdAt DATE (generated during Sync)
* updatedAt DATE (generated during Sync)

Associations: 
* Patient.hasMany.Appointment
* Patient.hasMany.Doctor


**Doctors**
* ID (generated during Sync)
* address 
* city
* state
* zipcode
* firstname STRING
* lastname STRING
* discipline STRING
* email STRING
* phone STRING
* username STRING
* password STRING
* account_id INTEGER
* createdAt DATE (generated during Sync)
* updatedAt DATE (generated during Sync)

Associations: 
* Doctor.hasMany.Patient
* Doctor.hasMany.Appointment

**Reviews**
* ID (generated during Sync)
* name STRING
* review STRING
* stars INTEGER
* createdAt DATE (generated during Sync)
* updatedAt DATE (generated during Sync)

Associations:
* Review.hasOne.Patient


### Model files ###

* appointment.js
* discipline.js
* doctor.js
* patient.js
* review.js


## Views (Handlebars) ##

(TK)

## Javascript ##

(TK)

## Routes ##

(TK)

## Style Guidelines ##

#### Handlebar layouts ####

(TK)

#### CSS Features ####

(TK)

#### Images, Icons, Glyphs ####

(TK)