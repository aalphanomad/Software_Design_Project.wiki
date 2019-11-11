Generating claim forms is one of the functionalities offered by the AlphaNomad application and website. Tutors are able to download their tutoring history as a PDF. 

Here's how it works on the Android application:

A Claim_Form class is used to assist in making the above-mentioned functionality possible.

The purpose of the Claim_Form class is to process any logic relating to a tutor generating a claim form. One can get to the Claim_form class via the HomeActivity class or the side navigation option. This class makes use of the form.xml file.
In order to generate a claim form, the tutor is required to select one of the courses that they have tutored, the venue where they have tutored and the start time and end time for which they have tutored. When the ‘Confirm’ button is selected, the form will be validated to ensure that invalid data does not get processed such as, if:

•	No course has been selected
•	The user has not entered a venue
•	The user has not entered a start time or end time
•	The end time is before the start time.

If there is no invalid data, Claim_Form will communicate with the BackgroundWorker class to establish a connection with the database to insert the entry into the database.
