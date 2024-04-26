![Screenshot 2024-04-26 at 1 31 21 PM](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/facbe1bb-98d8-4cc5-9055-ecd1dfb2259d)

# Models

## Price Elasticity of Demand Model
Price elasticity of demand measures the responsiveness of quantity demanded to changes in price. In measuring the responsiveness of MFLG’s customers to their products, we can then determine the revenue-maximising price. This model’s primary focus was on MFLG’s newest SkyOrb cable cars. 

**Data Collection**

Due to the absence of historical price data for the newly launched MFLG SkyOrb Cable Cars, we conducted surveys to gather insights from potential customers regarding their preferences, willingness to pay, and price sensitivity. We surveyed various demographic groups, including citizen and non-citizen adults and children, to grasp the price sensitivity within each segment. We inquired about the maximum price they were willing to pay for MFLG's latest cable car. The survey pricing was based on MFLG’s released pricing for their latest cable cars, and done in intervals of $5. Data collection was executed through diverse platforms, including reaching out to friends and family, surveys targeting NUS local and international students, and locations in Singapore with high tourist footfall. Over the two-week survey period, we obtained over 500 responses from different demographics.

**Modelling** 

Subsequently, we proceeded to model the relationship between price and quantity demanded. By plotting these variables, we computed Price Elasticity of Demand (PED) values at each data point. Leveraging our research and theoretical comprehension of the PED model, we identified the price at which PED equals 1 as the revenue-maximising price. This determination allowed us to extract the revenue-maximising price from the data.

**Frontend Query and Response**

We recognize the limitations of our survey in representing the target audience, given the short duration and sample size of our study. Should MFLG decide to conduct their own survey, we are able to provide them with the most updated PED value and the best price based on the model. MFLG is able to directly input their data through the dashboard, which will then be inserted into the database. This updated data will be refitted into the model and a new revenue-maximising price will be obtained and displayed on the dashboard for the user. 

## Price Optimization Model
Our price optimization model uses machine learning to optimize the price of the current cable cars for MFLG. 

**Data Collection**

MFLG is Singapore’s only cable car provider, and there are no other tourist attractions in Singapore that provide services similar to cable cars. Hence, we felt that the best way was to compare prices with overseas cable car service providers. We collected details from other country’s official cable car websites like price, type of trip (round-trip/one-way), age (child/adult/senior citizen), factors like snow and nature and compiled this information. 

**Modelling**

We conducted extensive research to decide how to best model our data, but ultimately decided to go with CatBoost. This is because CatBoost is excellent in handling categorical data and reduces the need for preprocessing on our end. It is also an extremely robust and accurate model, which we believe would ensure accurate predictions for the optimal price. 

**Frontend Query and Response**

Likewise, we recognise that overseas cable car data might not be the most accurate representation of Singapore’s cable car prices and therefore not the most ideal predictor. We thus allow MFLG to perform data collection and/or use historic data that they have collected to train the model. MFLG is able to directly input their data through the dashboard, which will then be inserted into the database. This updated data will be refitted into the model and a new optimal price for the old cable cars will be obtained and displayed on the dashboard for the user. 

## Competitor Analysis Page
The purpose of the competitor analysis page is to allow MFLG to view pricing changes and strategies (like bundle deals) of their Singapore competitors so that they can follow suit or collaborate.

**Data Collection**
We collected data from MFLG’s competitors - mainly tourist attractions in Singapore like Gardens By the Bay and Singapore Zoo to provide a record of their price changes over the past 10 years. Unfortunately, such data is not readily available online, nor are we able to request such data from the various organisations. As such, making assumptions about the economic situation and corresponding pricing strategies at that time was a fundamental part of the data collection process. 

# Database

## Database Creation
To store past and current data, we created a relational database in MySQL and established a connection to allow us to retrieve and insert data into it. 

## Database API Methods
We needed to allow the frontend to access and interact with our database so that the users of the app are able to retrieve, insert and delete data. We used the Flask application to act as this bridge between the frontend and the database at the backend - providing a way for the frontend to communicate with the database and perform various operations. 

![data_flows drawio](https://github.com/limshihlersean/dsa3101_group_project/assets/98541932/7120d7c9-13e3-457a-8ce9-793594ae2862)

**Retrieve Data (GET METHOD):**

When the user at the frontend wants to see required data in a specified table, they navigate to the “Update” page in the frontend to see data in that particular table. This will send a request from the frontend to the backend through Flask in the form of a GET request. An SQL query will then be executed and required data will be fetched. 

**Delete Data (DELETE METHOD):**

When the user at the frontend wants to delete rows from the existing database, they navigate to the “Update” page and select rows they want deleted. This will send a request from the frontend to the backend, containing selected rows that the user wants to delete in the form of a DELETE request. An SQL query will then be executed to delete the selected data from the database. 

**Insert Data (INSERT METHOD):**

If the user at the frontend wants to insert new rows to train their own data or make new visualizations to the existing database, they navigate to the “Insert” page and upload their files in the frontend. This will send a request from the frontend to the backend, containing rows that the user wants to insert in the form of an INSERT request. Upon receiving the request, we will validate the data sent over to the backend, checking that it meets the requirements of our database to maintain data integrity and for security. These requirements include correct data types, headers, binary encoding, dropping duplicate rows and rejecting null values. After verifying that the data has been validated, an SQL query will then be executed to insert the received data into the database.

Through the Flask application, the database at the backend is able to seamlessly integrate with the frontend to interact with the database. 

# Version Control and Deployment

## Version Control
In our project, version control is managed using Git, a distributed version control system. Git is used in conjunction with GitHub, a cloud-based Git repository hosting service. Both Git and GitHub enable us to track the changes made to our frontend and backend codebases over time efficiently. This gave us a detailed history of modification for project tracking and allows us to revert to any previous versions if necessary to ensure project stability. We were also able to enable concurrent work which increases the efficiency of the project.

In addition, we utilized the Git branching strategy. When the project was still in progress, we had many branches to work on our separate parts concurrently. For example, apart from the “main” branch, the backend team had their own branch and each page of the dashboard also had its own branch. We worked on the separate branches and tested the features. When everything was tested and the bugs were fixed, we merged the changes back into the “main” branch, which represents the stable production-ready code.

## Deployment Strategy
Our deployment process involves the usage of Git, GitHub and Docker to ensure smooth and reliable releases of new versions of both the front and backend. Both the frontend and backend are containerised using Docker. The Docker containers encapsulate the codes, runtime environments and dependencies which ensures a consistent environment, portability and to enable collaboration. Containerization allows us to package the entire application into lightweight, isolated containers which simplifies the deployment and ensures that the website functions correctly.

We utilized research.rlcatalyst website to deploy application on AWS EC2 Linux instance. Firstly, establishing a secure shell (SSH) connection to the EC2 instance. Then, we use secure copy (SCP) command to securely transfer our project from our local machine to the instance. After that, we proceed to run Docker on the EC2 instance by ensuring Docker is installed and running. Finally, after navigating into the project folder, we run the command “docker-compose up”, which ran our dockerized project on the EC2 instance. By deploying our app, we are able to maintain security and control over the application while allowing authorized users to access and use its functionalities seamlessly.


