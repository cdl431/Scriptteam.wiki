Class Diagram: <br/>
This diagram defines the structure of EZ-WATCH e-commerce system by illustrating different classes such as Guest, User, Buyer, Seller, Admin, Product, Order, and Search. It specifies their attributes, methods, and relationships, highlighting user roles and their interactions with products and orders.<br/>
![image](https://github.com/user-attachments/assets/eef1f7e3-4b12-4233-8c8d-d464eb28dc9f)
 
Use Case Diagrams:<br/>
The Admin, Guest, and User use case diagrams illustrate the different interactions within the e-commerce system, where admins manage users and transactions, guests browse and register, and users gain access to purchasing and product management features. These diagrams define role-specific functionalities and system access <br/>
![image](https://github.com/cdl431/Scriptteam/blob/6e382101ac241bc245e9ad4ecb6597b14f756334/Diagrams/Admin%20and%20Guest%20Use%20Case%20Diagrams.png)

![image](https://github.com/cdl431/Scriptteam/blob/6e382101ac241bc245e9ad4ecb6597b14f756334/Diagrams/User%20Use%20Case%20Diagram.png)

User Story 1 Sequence Diagram:<br/>
This illustrates the process of browsing and filtering products, showing how the system fetches and updates product lists based on user interactions. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/Story%201%20Sequence%20Diagram.png)

User Story 1 Activity/State Diagram:<br/>
The diagram represents the states a guest goes through while browsing, searching, or filtering products, leading to either continued browsing or user registration.<br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/Story%201%20Activity%20and%20State%20Diagram.png)

User Story 2 Sequence Diagram: <br/>
This diagram outlines the registration and login process, showing interactions between a guest, user, and admin for account approval. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/Screenshot%202025-03-06%20195421.png)

User Story 2 Activity/State Diagram: <br/>
This diagram diaplys structured flowchart of the registration and login process, covering input validation and access to personalized features upon successful login.<br/>

![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/Screenshot%202025-03-06%20195413.png)

User Story 3 Sequence Diagram:<br/>
This Diagram displays the process of filtering products, where user inputs (such as budget, brand, and item ID) affect product display. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/Screenshot%202025-03-07%20131203.png)

User Story 3 Activity/State Diagram:<br/>
This diagram Illustrates the states involved in product search and filtering, ensuring users can refine their search before viewing detailed product information.<br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/Screenshot%202025-03-06%20190422.png)

User Story 4 Sequence Diagram: <br/>
This diagram details the process of a user selecting a product, prompting the system to query the database for product details and return the information. If the product is not found, the system displays an error message. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/sequence%20diagram%20user%20story%204.png)

User Story 4 Activity/State Diagram:<br/>
This diagram represents the flow of retrieving product details, where the system fetches data from the database and either displays product information or an error message if the product is unavailable. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/ActivityDiagram%20User%20story%204.png)

User Story 5 Sequence Diagram:<br/>
This sequence diagram outlines the shopping cart process, showing how a user adds an item to the cart, updates the system, views the cart, and proceeds to checkout.<br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/User_Story_5_Sequence_Diagram.PNG)

User Story 5 Activity/State Diagram:<br/>
The diagram below visually represents the states a user transitions through when adding an item to the cart, verifying cart details, and completing checkout. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/User_Story_5_State_Activity_Diagram.PNG)

Architecture Diagram: <br/>
This diagram provides an overview of the website structure, showing how different pages like the Home, Shopping, Account, and Login pages are interconnected and interact with the browser and user registration module.<br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/architecture%20diagram.png)

Component Diagram: <br/>
This Diagram shows the system’s architecture, breaking it into frontend, backend API, and external services. The frontend handles UI interactions, the backend manages API calls, and external components like the SQL database and payment service handle transactions and data storage. <br/>
![](https://github.com/cdl431/Scriptteam/blob/main/Diagrams/component%20diagram.png)
