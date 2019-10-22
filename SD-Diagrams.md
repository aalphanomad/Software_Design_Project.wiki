The diagrams:

**Component Diagram:**

[[images/ComponentDiagram.png]]

The above diagram illustrates the interaction between different components of the AlphaNomad application and website. The application and the website have a variety of functions(as explained in the adjacent block) which require information to be stored in a database. The PHP API allows the application or the website to access data from the database which is stored on the server. PHP will fetch data from the database and return results to the application or the website. This data can then be utilized in the functionality of the application/website. The application and the website then project this data to the user. 



**Deployment Diagram:**

[[pictures/DeploymentDiagram.png]]


The current versions of the AlphaNomad application and website require three physical devices, the user's device, a lamp server for the database and a web server. The user's device may be a cellphone or a tablet that downloads the application or visits the website through a browser. The server allows the application or website to communicate with the database which stores all the information and data of all users. The server and the user's device communicate through TCP/IP.

**Activity Diagram** 

[[images/ActivityDiagram.png]]

The activity diagram illustrates the sequence in which users may navigate the functionality of the application and website. Users will be directed to the Homescreen after they have logged in. They will then be able to generate a claims form by entering the details of the session or they will be able to view their claims history for the month, where they can also download a PDF of their claims.

**Sequence Diagram For Mobile Application**

[[images/SequenceDiagram.png]]

The sequence diagram shows the processes that are carried out for each service that the application offers. It shows how the user, the device and the database interact with the application for each service.

**Sequence Diagram For Website**

[[images/SequenceDiagramWebsite.png]]

The sequence diagram shows the processes that are carried out for each service that the website offers. It shows how the user, the device and the database interact with the website for each service.

**Use Case Diagram For The Mobile Application**

[[images/UseCase.png]]

The Use Case Diagram above describes the interaction between each user with the application. It shows which type of user can access a specific piece of information on the mobile application. 

**Use Case Diagram For The Website**

[[images/UseCaseWebsite.png]]

The Use Case Diagram above describes the interaction between each user with the website. It shows which type of user can access a specific piece of information on the website. 