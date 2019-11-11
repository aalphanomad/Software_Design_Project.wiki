Another type of functionality that is offered by the AlphaNomad application and website is the history of claims. Each tutor may view his/her claims for the current month and they also have the option of viewing their claim history from previous months. They will be shown all the jobs that they did during their tutoring career.

The Claim_History class takes care of this.

The purpose of the Claim_History class is to allow the tutor to view information regarding their past claims. The information that will be available to the tutor will be details such as:

•	Course tutored 
•	duration
•	venue
•	date 
•	status of claim

The class makes use of the claim_list.xml file.
Claim_History communicates with the BackgroundWorker class  to establish a connection with the database to retrieve the information regarding the claims of a particular tutor. The background worker will then send this information to the Claim_History claim where the information will be displayed as a ListView. The user can also click on a ListItem to view more details of a claim or if they wish to verify a claim. The information can also be made available as a downloadable PDF.
