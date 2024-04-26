# Front-End Development

## Home Page:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/fee28c59-7730-4ca1-b958-b20ab8b91e93)

We needed a page to tie everything together. As such, a home page was born that featured the latest cable car released by MFLG and some information regarding the project. As this application was built for MFLG’s use, we included a link that led to their main website.
 
## Data Input Interface:

In order to improve modularity and clarity, we chose to separate our Data Input Interface into Upload and Update. This makes it more convenient for the user to use and also helps the developer keep the codebase clean, modular, and easier to maintain or update.

### Upload:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/cfcd5384-70f9-4970-a8e0-f34ce401982e)

Within the Upload page, we made a total of five sections that represented the five datasets that would be stored in the database. There was a “Browse files” section inside each tab that allows the user to easily upload their own dataset. Above this section, shows the layout of the columns needed to be filled. The frontend had formulated its own data validation to check for potential problems during upload. When any of these errors occur, a message would be prompted accordingly. 


The table below details the potential error and message that would be given to the user:
| Error                  | Message                                                                                       |
|------------------------|-----------------------------------------------------------------------------------------------|
| Empty value inputted   | Your data has empty values. Please fill it in.                                                |
| Mismatched column names| Column names in the uploaded file do not match with database column names.                    |
| Mismatched data type   | Data type of column '{col}' does not match with database data type. Should be '{correct_col}' |

### Update:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/103de133-00f8-4ae7-ad95-744ffc0b9f5a)

The update page is designed so that the user can have easy viewing and access to the backend dataset. If the user would like to delete any of the row(s) in the table, they would have to click the checkbox in the “Select” column. The selected row(s) would be shown in the “Your selection” table. Then, the “Delete” button would be prompted for the user to delete those selected rows. When the data has been deleted from the dataset in the backend, the user would be shown below the updated table without the deleted row(s). This page is once again available for all five datasets.
 
## Competitor Analysis Page:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/7721b854-357f-4b83-a2f4-82e309cddf6f)

The Competitor Analysis Page was designed so that the users can select which type of visualisation they would like to view using the sidebar. When selected, the respective visualisations would appear on the main page.

The visualisations used in our dashboard were all built using the altair library package on python. This package helps us achieve the level of interactivity we wanted for our users. For added customizability, the streamlit package also allowed for our users to filter and select the categories they would like to use for their visualisations.

As for the five different types of visualisations that we had created, each of them were carefully selected to give the user a specific type of information on their competitor. This information would not be easily gained when just looking at the dataset.
 
The five visualisations used in this page were linked to the first four datasets in the Upload and Update pages. SQL queries are used on the datasets to manipulate and derive specific tables of data that create the visualisations. As such, the user can always receive newly updated visualisations based on the new data they upload into our database. Do note that for every visualisation created, the user can always hover over the visualisation to attain more detailed information regarding a specific instance.

### Cable Car Price Analysis:
The dual scatterplot visualisation serves as a vital tool for competitive analysis by displaying how cable car prices vary with ride duration and distance across different countries. The scatterplots enable users to observe economic patterns, with typically wealthier countries showing higher prices, suggesting a correlation between a country's economic status and the pricing of its attractions.
 
This visualisation allows users to selectively examine the pricing strategies of competitors in both similar and varying economic contexts by filtering for specific countries. Such a comparative view is essential for the user to assess whether their prices are competitive, especially when considering the economic disparities between different regions.
 
By leveraging these insights, the users can strategically align their pricing with market standards, taking into account the economic differences reflected in the visualisation. This can aid in determining if their pricing strategy should be adjusted to either capitalise on higher willingness to pay in wealthier countries or to offer more competitive rates in less affluent regions to attract a larger customer base.
 
### Standard Pricing Overview:
 
The "Standard Pricing Overview" visualisation is designed to provide an at-a-glance comparison of cable car fares across different demographic segments and competitors, both within Singapore and internationally. By utilising a bar chart format, it allows users to quickly identify how pricing for adults, children, and seniors differs among various attractions.
 
This visualisation is particularly useful for users to understand competitive pricing structures within the market. The ability to filter by age group and location (local vs. overseas) helps MFLG to benchmark their prices against those of their competitors, considering the demographic they are targeting.
 
### Dynamic Pricing Chart:

This visualisation is a crucial tool for understanding the pricing strategy of competitors over time. It displays time series line graphs that represent the evolution of prices for different age groups across various local attractions.
 
This visualisation's utility lies in its ability to track and display pricing trends over a span of years. Users can identify not only the current pricing strategies of their competitors but also how those strategies have adapted to market changes over time. With interactive tooltips, users can delve into specific points in time to understand the rationale behind price changes, such as economic shifts, policy changes, or significant market events.
 
The chart's segmentation by age demographics is particularly insightful, allowing MFLG to discern if competitors are targeting specific age groups with their pricing strategies—like offering greater discounts at certain times of the year for children, seniors, etc. By analysing these trends, MFLG can refine their pricing models to remain competitive and to anticipate future market movements.
 
### Local Discount:

The "Local Discounts" visualisation on the Competitor Analysis Dashboard is instrumental in showcasing the extent of discounts offered by local attractions to Singaporean citizens. The bar chart clearly illustrates the difference between the original price and the discounted price offered to various age groups, such as adults, children, etc. This visualisation is another way to benchmark their own discount rates against other local attractions, ensuring their offers are competitive.
 
### Bundled Discount:

The visualisation is designed to inform MFLG's strategic planning by detailing the discounting practices for package deals offered by local competitors. The visualisation is split into two segments: one for locals and the other for non-locals, each presented as horizontal bar charts that quantify the percentage discount applied to bundled offerings as opposed to purchasing attractions individually.
 
By analysing these charts, MFLG can gain insights into how competitors structure discounts for different demographic groups, such as adults, children, etc. The visualisation also compares the attractiveness of deals offered to local residents versus those available to tourists, which can be crucial for MFLG in developing competitive yet profitable pricing strategies.

## Price Optimised Pages:

As we were creating our product, the backend team realised that there were going to be two separate methods of calculating and determining the optimal price for old and new cable cars respectively. Consequently, we decided it would be better to split the price optimised page into two and design a layout that caters to our method of optimisation.
 
### Optimise (Old Cable Car Pricing):

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/ac2c1a58-4066-4d0f-b906-2477843041d8)

The "Price Optimization" feature integrates a user-interactive model that calculates the optimal pricing for old cable car rides. It allows for adjustments based on variables such as the annual customer volume, age category of the customer, type of trip (e.g., round trip), and customer citizenship status. This flexibility in the model caters to the customization of ticket prices according to diverse customer segments.
 
Parameters are prominently displayed on the main interface, utilizing the available space efficiently for ease of access and input by the user. This design choice ensures that users can easily manipulate the parameters without navigating away from the page, enhancing the user experience by streamlining the process of price calculation.
 
### Price Elasticity of Demand (New Cable Car Pricing):

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/0ba1a904-8fc2-4b92-835e-6546df58013d)

The page is designed to optimize pricing of the new cable car by evaluating how changes in price impact the quantity sold. This section features an interface allowing the selection of customer segments based on citizenship status and age group. The filtered dataset then informs a demand curve, visualized as a graph showing the relationship between price and quantity. The analysis identifies the Price Elasticity of Demand (PED) at various price levels, pinpointing where demand is most sensitive to price changes.
 
The identified "Closest PED" value, along with the corresponding price, guides the decision for setting prices. The data-driven approach of this tool ensures that pricing strategies are not based on intuition but on quantifiable metrics, allowing MFLG to make informed pricing decisions aligned with market dynamics.

# Back-End Development

![Screenshot 2024-04-26 at 1 31 21 PM](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/facbe1bb-98d8-4cc5-9055-ecd1dfb2259d)

## Models

### Price Elasticity of Demand Model
Price elasticity of demand measures the responsiveness of quantity demanded to changes in price. In measuring the responsiveness of MFLG’s customers to their products, we can then determine the revenue-maximising price. This model’s primary focus was on MFLG’s newest SkyOrb cable cars. 

**Data Collection**

Due to the absence of historical price data for the newly launched MFLG SkyOrb Cable Cars, we conducted surveys to gather insights from potential customers regarding their preferences, willingness to pay, and price sensitivity. We surveyed various demographic groups, including citizen and non-citizen adults and children, to grasp the price sensitivity within each segment. We inquired about the maximum price they were willing to pay for MFLG's latest cable car. The survey pricing was based on MFLG’s released pricing for their latest cable cars, and done in intervals of $5. Data collection was executed through diverse platforms, including reaching out to friends and family, surveys targeting NUS local and international students, and locations in Singapore with high tourist footfall. Over the two-week survey period, we obtained over 500 responses from different demographics.

**Modelling** 

Subsequently, we proceeded to model the relationship between price and quantity demanded. By plotting these variables, we computed Price Elasticity of Demand (PED) values at each data point. Leveraging our research and theoretical comprehension of the PED model, we identified the price at which PED equals 1 as the revenue-maximising price. This determination allowed us to extract the revenue-maximising price from the data.

**Frontend Query and Response**

We recognize the limitations of our survey in representing the target audience, given the short duration and sample size of our study. Should MFLG decide to conduct their own survey, we are able to provide them with the most updated PED value and the best price based on the model. MFLG is able to directly input their data through the dashboard, which will then be inserted into the database. This updated data will be refitted into the model and a new revenue-maximising price will be obtained and displayed on the dashboard for the user. 

### Price Optimization Model
Our price optimization model uses machine learning to optimize the price of the current cable cars for MFLG. 

**Data Collection**

MFLG is Singapore’s only cable car provider, and there are no other tourist attractions in Singapore that provide services similar to cable cars. Hence, we felt that the best way was to compare prices with overseas cable car service providers. We collected details from other country’s official cable car websites like price, type of trip (round-trip/one-way), age (child/adult/senior citizen), factors like snow and nature and compiled this information. 

**Modelling**

We conducted extensive research to decide how to best model our data, but ultimately decided to go with CatBoost. This is because CatBoost is excellent in handling categorical data and reduces the need for preprocessing on our end. It is also an extremely robust and accurate model, which we believe would ensure accurate predictions for the optimal price. 

**Frontend Query and Response**

Likewise, we recognise that overseas cable car data might not be the most accurate representation of Singapore’s cable car prices and therefore not the most ideal predictor. We thus allow MFLG to perform data collection and/or use historic data that they have collected to train the model. MFLG is able to directly input their data through the dashboard, which will then be inserted into the database. This updated data will be refitted into the model and a new optimal price for the old cable cars will be obtained and displayed on the dashboard for the user. 

### Competitor Analysis Page
The purpose of the competitor analysis page is to allow MFLG to view pricing changes and strategies (like bundle deals) of their Singapore competitors so that they can follow suit or collaborate.

**Data Collection**
We collected data from MFLG’s competitors - mainly tourist attractions in Singapore like Gardens By the Bay and Singapore Zoo to provide a record of their price changes over the past 10 years. Unfortunately, such data is not readily available online, nor are we able to request such data from the various organisations. As such, making assumptions about the economic situation and corresponding pricing strategies at that time was a fundamental part of the data collection process. 

## Database

### Database Creation
To store past and current data, we created a database in MySQL and established a connection to allow us to retrieve and insert data into it. 

### Database API Methods
We needed to allow the frontend to access and interact with our database so that the users of the app are able to retrieve, insert and delete data. We used the Flask application to act as this bridge between the frontend and the database at the backend - providing a way for the frontend to communicate with the database and perform various operations. 

**Retrieve Data (GET METHOD):**

When the user at the frontend wants to see required data in a specified table, they navigate to the “Update” page in the frontend to see data in that particular table. This will send a request from the frontend to the backend through Flask in the form of a GET request. An SQL query will then be executed and required data will be fetched. 

**Delete Data (DELETE METHOD):**

When the user at the frontend wants to delete rows from the existing database, they navigate to the “Update” page and select rows they want deleted. This will send a request from the frontend to the backend, containing selected rows that the user wants to delete in the form of a DELETE request. An SQL query will then be executed to delete the selected data from the database. 

**Insert Data (INSERT METHOD):**

If the user at the frontend wants to insert new rows to train their own data or make new visualizations to the existing database, they navigate to the “Insert” page and upload their files in the frontend. This will send a request from the frontend to the backend, containing rows that the user wants to insert in the form of an INSERT request. Upon receiving the request, we will validate the data sent over to the backend, checking that it meets the requirements of our database to maintain data integrity and for security. After verifying that the data has been validated, an SQL query will then be executed to insert the received data into the database.

Through the Flask application, the database at the backend is able to seamlessly integrate with the frontend to interact with the database. 

# Integration and Quality Assurance

## Front-End Technical Stack and Libraries Used:
| Library        | Version   | Description                                                                                              |
|----------------|-----------|----------------------------------------------------------------------------------------------------------|
| Altair         | 5.3.0     | A Python library for declarative statistical visualisation that allows creating interactive visualisations with ease. |
| Attrs          | 23.2.0    | A library for creating classes without boilerplate code, enhancing code readability and maintainability. |
| Blinker        | 1.7.0     | A lightweight event signalling library used for communication between different components in the application. |
| Cachetools     | 5.3.3     | Provides caching mechanisms to improve performance by storing frequently accessed data.                  |
| Certifi        | 2024.2.2  | A library for providing the trusted CA certificates bundle for SSL/TLS connections.                      |
| Click          | 8.1.7     | A Python package for creating command-line interfaces (CLIs) with a simple and intuitive syntax.         |
| Gitdb          | 4.0.11    | Libraries for interacting with Git repositories, useful for version control and collaboration.           |
| GitPython      | 3.1.43    |                                                                                                          |
| Jinja2         | 3.1.3     | A template engine for Python used for generating dynamic content in web applications.                    |
| Markdown-it-py | 3.0.0     | A Markdown parser and renderer for Python, enabling the conversion of Markdown text into HTML.           |
| Matplotlib     | v3.8.4    | A popular plotting library for Python, commonly used for creating static, animated, and interactive visualisations. |
| NumPy          | v1.26.4   | A fundamental package for scientific computing with Python, providing support for arrays, matrices, and mathematical functions. |
| Pandas         | v2.2.1    | A data manipulation and analysis library for Python, offering powerful data structures and operations.    |
| Pydeck         | v0.8.1b0  | A set of Python bindings for Deck.gl, enabling the creation of interactive data visualisations on maps.   |
| Requests       | v2.31.0   | A HTTP library for Python, used for making HTTP requests and handling responses.                         |
| Streamlit      | v1.32.2   | A Python library for building interactive web apps with simple Python scripts, ideal for data-driven applications. |

## Back-End Technical Stack and Libraries Used:
| Library              | Version  | Description                                                                                             |
|----------------------|----------|---------------------------------------------------------------------------------------------------------|
| Blinker              | v1.7.0   | A lightweight event signalling library, also used in the frontend, for efficient communication within the backend components. |
| CatBoost             | v1.2.3   | A gradient boosting library used for machine learning tasks, particularly effective for categorical feature handling. |
| Contourpy            | v1.2.1   | A library for contour plotting and visualisation, enhancing data representation capabilities.          |
| Flask                | v3.0.2   | A micro web framework for Python used for developing web applications with minimalistic yet powerful features. |
| MySQL Connector-Python| v8.3.0  | A Python driver for MySQL databases, facilitating database connectivity and interaction.               |
| Plotly               | v5.20.0  | A plotting library for Python used for creating interactive and visually appealing plots and charts.    |
| Scikit-Learn         | v1.4.2   | A machine learning library for Python, offering a wide range of algorithms and tools for data analysis and modelling. |

## Additional Technologies Used:

Docker: Containerization technology used for packaging the frontend and backend components into isolated environments for deployment and scalability.

Virtual Environment: Used for creating isolated Python environments to manage dependencies and ensure consistency across different environments.

# Future Improvements
To ensure the ease of usage of the dashboard for our users and to obtain the most updated optimal price for the prices of cable car tickets, some planned features can be implemented to the dashboard should this project be continued. 

## Planned Features
For the planned features, we placed an approximate timeline (measures in quarters(Q) of the year) for each of the improvements.

### Further Categorisation of Competitor Attractions (Q3-4 2024)

In the “Competitor Analysis” page, under the “Standard Pricing Overview” and “Dynamic Pricing” section, users can currently see the price of each attraction categorised by age range and the price change over time respectively. For example, for the local attractions, the prices of  Gardens by the Bay, the Singapore Zoo, Universal Studio Singapore, etc are compared to one another. However, these attractions differ significantly in terms of their thrill factor, the views they provide and the duration in which one would stay for. 

An enhancement would be to further categorise these attractions into thrill factors and other criteria that the public deem significant. To do so, we can gather sentiments from the public by scrapping and training their feedback on platforms like Google reviews in a Natural Language Processing model. 
 With this new feature, users can categorise these attractions more efficiently against their market competitors, adjust their prices accordingly and also improve their product to maintain their competitive edge in the Singapore market.

### Evaluation of bundled discounts (Q4 2024)
In the “Competitor Analysis” page under the “Bundled Discount” section, users can currently see percentage discounts for different bundles, categorised by age range and whether the consumers are locals. 

For future improvements, research can be done to find out about the reviews consumers have of each of these bundles and their estimated customer volume per year, generated into a score for receptivity. The score obtained by each of these bundles could be reflected in the colour of their respective bars in the visualisation. 
For example, if 4 parks pass has the highest receptivity, its bar would be in dark blue and the bundle with the lowest receptivity would have a bar in light blue.
 
### Price Optimisation model (Q1-2 2025)
Currently, in the “Optimise” page, the model is trained by a set of data that was scrapped from the web and obtained from various sources. The users would only have to input a set of values for 4 parameters to obtain the optimised price. 

Additionally, in the “Upload” and “Update” page, users can upload their customised data or make edits to the datasets that we have. However, this updated data will only be stored in a database and the price optimisation model would remain the same. This means that the price optimisation model would have been trained by the original data and not the updated one.

The short term solution to this is to retrain the model  with updated data every quarter. This is to ensure that the price optimization is according to the most updated data.

In the long run, the new data users upload or update would be the newest data and a new button “Retrain model” can be included in the “Optimise” page. The model would be retrained with the new data and the latest optimised price would be generated.

## User Feedback Integration
We would regularly solicit feedback from users through surveys, user testing sessions, and support interactions. Additionally, we would incorporate user suggestions and pain points into the roadmap to address their needs effectively.

## Continuous Improvement
To ensure continuous improvement, we would iterate and refine the roadmap based on evolving user requirements, preferences and market trends. We also maintain flexibility to adapt to changing priorities and emerging opportunities to contribute to the success of the project.




