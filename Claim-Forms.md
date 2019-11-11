Generating claim forms is one of the functionalities offered by the AlphaNomad application and website. The system only allows the tutor to submit a claim for a course which has been validated by an admin. If none of the tutor's courses have been accepted, the tutor will be prohibited from creating a claims form.

In order to implement this, the ClaimForm class is responsible for any logic relating to a tutor generating a claim form. One can get to the Claim_form class via the HomeActivity class or the side navigation option. This class makes use of the form.xml file.
In order to generate a claim form, the tutor is required to select one of the courses that they have tutored, the venue where they have tutored and the start time and end time for which they have tutored. When the ‘Confirm’ button is selected, the form will be validated to ensure that invalid data does not get processed such as, if:

•	No course has been selected
•	The user has not entered a venue
•	The user has not entered a start time or end time
•	The end time is before the start time.

If there is no invalid data, Claim_Form will communicate with the BackgroundWorker class to establish a connection with the database to insert the entry into the database.
