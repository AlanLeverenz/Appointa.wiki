# Welcome to the Project-Two wiki!

The app for Project-Two is called **Appointa**.

## What Appointa does

### Use Cases

**What the user can do**

From the splash page, the user selects Patient or Doctor as their entry into the app.

PATIENT ENTRY
1. As there is no sign-in or register option, the user selects a patient from a list provided by the database and clicks on the Next button.
2. In the next page (patient dashboard), the patient sees:
   1. A list of their appointments (id=PatientId), if any.
   2. A Request button to request an appointment.
      1. A form appears with a Submit button to create the appointment record.
      2. The appointment list is updated with the new appointment. 
      3. The server sends an email to the doctor selected in the appointment form (status="new").
      4. The server also sends a notification email to the patient that an appointment was requested.
   3. Each appointment in the list is href'd. Clicking on the appointment will display its details.
      1. In the details there is a Cancel button and a Return button (returns to the previous page)
      2. The Cancel button changes the status of the appointment (status="cancelled"). The server notifies the doctor via email.
 
DOCTOR ENTRY
1. As there is no sign-in or register option, the user selects a doctor from a list provided by the database and clicks on the Next button.
2. A list of the doctor's appointments appears (if any). 
   1. Each appointment in the list is href'd. Clicking on the appointment will display its details.
   2. In the details there is a Confirm button and a Return button (returns to the previous page).
   3. The Confirm button changes the status of the appointment (status="confirmed"). The server notifies the patient via email.
3. After the appointment, the doctor can go back and edit the details of the appointment record. The appointment appears as an editable form.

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
* tests STRING
* diagnosis STRING
* medications STRING
* treatment_plan STRING
* forward_to_billing BOOLEAN
* status STRING (restricted to New, Confirmed, or Cancelled)
* createdAt DATE (generated during Sync)
* updatedAt DATE (generated during Sync)
* PatientId
* DoctorId

Associations: 
* Appointment.belongsTo.Patient
* Appointment.belongsTo.Doctor

**Patients**
* ID (generated during Sync)
* firstname STRING
* lastname STRING
* email STRING
* phone STRING
* address STRING
* city STRING
* state STRING
* zip STRING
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
* firstname STRING
* lastname STRING
* discipline STRING
* email STRING
* phone STRING
* address STRING
* city STRING
* state STRING
* zipcode STRING
* username STRING
* password STRING
* account_id INTEGER
* createdAt DATE (generated during Sync)
* updatedAt DATE (generated during Sync)

Associations: 
* Doctor.hasMany.Patient
* Doctor.hasMany.Appointment

### Model files ###

* appointment.js
* discipline.js
* doctor.js
* patient.js

### Layout File(s) ###

Main.handlebars

### View Files ###

* index.handlebars
* a-patient.handlebars
* a-doctor.handlebars
* a-patient-request-form.handlebars
* r-patient-profile.handlebars
* a-doctor-edit.handlebars

### Route Files ###

* index.js
* a-patient-route.js
* a-doctor-route.js
* a-patient-appt-route.js
* a-doctor-appt-route.js
* a-request-route.js
* a-confirm-route.js
* a-cancel-route.js
* r-patient-profile-route.js
* a-doctor-edit-appt.js

## View & Routes Summary ##

Here is a draft outline of the view pages and a brief outline of their actions, url’s, routes and db queries:

SPLASH PAGE ===========================

* Route URL: “/”
* View file: “index.handlebars”

* LINK: "Patient"
1. User: Click to render the “a-patient.handlebars” view file
1. Route URL: “/patient”
1. Route file: “a-patient-route.js”
1. DB query: “findAll appointments referenced by the patientID”
1. Javascript: append each appointment item to a list

* LINK: "Doctor"
1. User: Click to render the “a-doctor.handlebars” view file
1. Route URL: “/doctor”
1. Route file: “a-doctor-route.js”
1. DB query: “findAll appointments referenced by doctorID”
1. Javascript: append each appointment item to a list

PATIENT PAGE =======================
 
* View file: “a-patient.handlebars”
* Description: List of appointments (if any) and a button to request an appointment.
* Button: Request
* Link: Each list item has a link to the Appointment record detail
* Link action URL: “/appointment/patient/:id”
* Route file: "a-patient-appt-route.js"
* Sort: DATETIME Desc
* Search status field (options are: new, confirmed, cancelled)

DOCTOR PAGE =======================

* View file: “a-doctor.handlebars”
* Description: List of appointments (if any)
* Link: Each list item has a link to the Appointment record detail
* Link action URL: “/appointment/doctor/:id”
* Route file: "a-doctor-appt-route.js"
* Sort: DATETIME Desc
* Search status field (options are: new, confirmed, cancelled)

PATIENT REQUEST APPOINTMENT FORM =======================

* View file: “a-patient-request-form.handlebars”
* Description: Request appointment form
* Button: Submit
* Button action URL: “/request”
* Route file: "a-request-route.js"
* Route action: CREATE record in the database. (status=“new”)

APPOINTMENT DETAILS (PATIENT) =======================

* View file: “a-patient-show-appointment.handlebars”
* Description: Selected fields of the appointment
* Button: Cancel
* Button action URL: “/cancel/:id”
* Route file: "a-cancel-route.js"
* Route action: Destroy appointment

APPOINTMENT DETAILS (DOCTOR) =======================

* View file: “a-doctor-appointment.handlebars”
* Description: Selected fields of the appointment
* Button: Confirm
* Button action URL: /confirm/:id”
* Route file: "a-confirm-route.js"
* Route action: Update appointment (status=”confirm”)

PATIENT PROFILE DETAILS ========================

* View file: r-patient-profile.handlebars
* (more TK)

DOCTOR EDIT APPOINTMENT ===========================

* View file: a-doctor-edit-appt.handlebars
* Route file: a-doctor-edit-appt.js
* (more TK)

## Style Guidelines ##

#### CSS Features ####

(TK)

#### Images, Icons, Glyphs ####

(TK)