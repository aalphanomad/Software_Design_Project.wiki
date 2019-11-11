Another type of functionality that is offered by the AlphaNomad application and website is the history of claims. This functionality allows the tutor to either view their claims for a specific month or to view their history. This PDF can then submitted to Faculty for processing.


The purpose of the Claim_History class is to allow the tutor to view information regarding their past claims. The information that will be available to the tutor will be details such as:

•	Course tutored 
•	duration
•	venue
•	date 


The class makes use of the claim_list.xml file.
Claim_History communicates with the BackgroundWorker class  to establish a connection with the database to retrieve the information regarding the claims of a particular tutor. The background worker will then send this information to the Claim_History claim where the information will be displayed as a ListView. The user can also click on a ListItem to view more details of a claim or if they wish to verify a claim. The information can also be made available as a downloadable PDF.
