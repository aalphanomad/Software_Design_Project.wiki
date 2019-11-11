The RegisterActivity class allows new users to register and create a profile on the application. 

The purpose of this class is to allow tutors and lecturers to register on the platform. In order to register, the user is required to provide the following details:

•	Name
•	Wits student number
•	Password
•	Whether they are on PMA(Postgraduate Merit Award)
•	A maximum of 5 courses they would like to tutor
•       A transcript

When the users has completed the form, the form will be validated to ensure no invalid data has been entered(or if any of the field are empty). Thereafter, RegisterActivity communicates with Background worker to establish a connection with the database in order to insert the details into the database. The RegisterActivity makes use of the activity_register.xml file.
