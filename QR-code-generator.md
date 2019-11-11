Once a tutor has completed a claim form, they will then be able to generate a QR code which will be scanned by the lecturer to validate that claim. 

The qrGenerator class does the following:

The purpose of this class is to accept data received from the Claim_Form class and to generate a QR code that represents that data. The qrGenerator class works closely with the qrScanner class which is made available to lecturers to scan the QR code. Once the QR code is scanned, a connection to the database is established via the backgroundworker class to update the values in the database if necessary. The qrGenerator class makes use of the qrgenerator.xml file.