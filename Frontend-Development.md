# Home Page:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/fee28c59-7730-4ca1-b958-b20ab8b91e93)

We needed a page to tie everything together. As such, a home page was born that featured the latest cable car released by MFLG and some information regarding the project. As this application was built for MFLG’s use, we included a link that led to their main website.
 
# Data Input Interface:

In order to improve modularity and clarity, we chose to separate our Data Input Interface into Upload and Update. This makes it more convenient for the user to use and also helps the developer keep the codebase clean, modular, and easier to maintain or update.

## Upload:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/cfcd5384-70f9-4970-a8e0-f34ce401982e)

Within the Upload page, we made a total of five sections that represented the five datasets that would be stored in the database. There was a “Browse files” section inside each tab that allows the user to easily upload their own dataset. Above this section, shows the layout of the columns needed to be filled. The frontend had formulated its own data validation to check for potential problems during upload. When any of these errors occur, a message would be prompted accordingly. 


The table below details the potential error and message that would be given to the user:
| Error                  | Message                                                                                       |
|------------------------|-----------------------------------------------------------------------------------------------|
| Empty value inputted   | Your data has empty values. Please fill it in.                                                |
| Mismatched column names| Column names in the uploaded file do not match with database column names.                    |
| Mismatched data type   | Data type of column '{col}' does not match with database data type. Should be '{correct_col}' |

## Update:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/103de133-00f8-4ae7-ad95-744ffc0b9f5a)

The update page is designed so that the user can have easy viewing and access to the backend dataset. If the user would like to delete any of the row(s) in the table, they would have to click the checkbox in the “Select” column. The selected row(s) would be shown in the “Your selection” table. Then, the “Delete” button would be prompted for the user to delete those selected rows. When the data has been deleted from the dataset in the backend, the user would be shown below the updated table without the deleted row(s). This page is once again available for all five datasets.
 
# Competitor Analysis Page:

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/7721b854-357f-4b83-a2f4-82e309cddf6f)

The Competitor Analysis Page was designed so that the users can select which type of visualisation they would like to view using the sidebar. When selected, the respective visualisations would appear on the main page.

The visualisations used in our dashboard were all built using the altair library package on python. This package helps us achieve the level of interactivity we wanted for our users. For added customizability, the streamlit package also allowed for our users to filter and select the categories they would like to use for their visualisations.

As for the five different types of visualisations that we had created, each of them were carefully selected to give the user a specific type of information on their competitor. This information would not be easily gained when just looking at the dataset.
 
The five visualisations used in this page were linked to the first four datasets in the Upload and Update pages. SQL queries are used on the datasets to manipulate and derive specific tables of data that create the visualisations. As such, the user can always receive newly updated visualisations based on the new data they upload into our database. Do note that for every visualisation created, the user can always hover over the visualisation to attain more detailed information regarding a specific instance.

## Cable Car Price Analysis:
The dual scatterplot visualisation serves as a vital tool for competitive analysis by displaying how cable car prices vary with ride duration and distance across different countries. The scatterplots enable users to observe economic patterns, with typically wealthier countries showing higher prices, suggesting a correlation between a country's economic status and the pricing of its attractions.
 
This visualisation allows users to selectively examine the pricing strategies of competitors in both similar and varying economic contexts by filtering for specific countries. Such a comparative view is essential for the user to assess whether their prices are competitive, especially when considering the economic disparities between different regions.
 
By leveraging these insights, the users can strategically align their pricing with market standards, taking into account the economic differences reflected in the visualisation. This can aid in determining if their pricing strategy should be adjusted to either capitalise on higher willingness to pay in wealthier countries or to offer more competitive rates in less affluent regions to attract a larger customer base.
 
## Standard Pricing Overview:
 
The "Standard Pricing Overview" visualisation is designed to provide an at-a-glance comparison of cable car fares across different demographic segments and competitors, both within Singapore and internationally. By utilising a bar chart format, it allows users to quickly identify how pricing for adults, children, and seniors differs among various attractions.
 
This visualisation is particularly useful for users to understand competitive pricing structures within the market. The ability to filter by age group and location (local vs. overseas) helps MFLG to benchmark their prices against those of their competitors, considering the demographic they are targeting.
 
## Dynamic Pricing Chart:

This visualisation is a crucial tool for understanding the pricing strategy of competitors over time. It displays time series line graphs that represent the evolution of prices for different age groups across various local attractions.
 
This visualisation's utility lies in its ability to track and display pricing trends over a span of years. Users can identify not only the current pricing strategies of their competitors but also how those strategies have adapted to market changes over time. With interactive tooltips, users can delve into specific points in time to understand the rationale behind price changes, such as economic shifts, policy changes, or significant market events.
 
The chart's segmentation by age demographics is particularly insightful, allowing MFLG to discern if competitors are targeting specific age groups with their pricing strategies—like offering greater discounts at certain times of the year for children, seniors, etc. By analysing these trends, MFLG can refine their pricing models to remain competitive and to anticipate future market movements.
 
## Local Discount:

The "Local Discounts" visualisation on the Competitor Analysis Dashboard is instrumental in showcasing the extent of discounts offered by local attractions to Singaporean citizens. The bar chart clearly illustrates the difference between the original price and the discounted price offered to various age groups, such as adults, children, etc. This visualisation is another way to benchmark their own discount rates against other local attractions, ensuring their offers are competitive.
 
## Bundled Discount:

The visualisation is designed to inform MFLG's strategic planning by detailing the discounting practices for package deals offered by local competitors. The visualisation is split into two segments: one for locals and the other for non-locals, each presented as horizontal bar charts that quantify the percentage discount applied to bundled offerings as opposed to purchasing attractions individually.
 
By analysing these charts, MFLG can gain insights into how competitors structure discounts for different demographic groups, such as adults, children, etc. The visualisation also compares the attractiveness of deals offered to local residents versus those available to tourists, which can be crucial for MFLG in developing competitive yet profitable pricing strategies.

# Price Optimised Pages:

As we were creating our product, the backend team realised that there were going to be two separate methods of calculating and determining the optimal price for old and new cable cars respectively. Consequently, we decided it would be better to split the price optimised page into two and design a layout that caters to our method of optimisation.
 
## Optimise (Old Cable Car Pricing):

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/ac2c1a58-4066-4d0f-b906-2477843041d8)

The "Price Optimization" feature integrates a user-interactive model that calculates the optimal pricing for old cable car rides. It allows for adjustments based on variables such as the annual customer volume, age category of the customer, type of trip (e.g., round trip), and customer citizenship status. This flexibility in the model caters to the customization of ticket prices according to diverse customer segments.
 
Parameters are prominently displayed on the main interface, utilizing the available space efficiently for ease of access and input by the user. This design choice ensures that users can easily manipulate the parameters without navigating away from the page, enhancing the user experience by streamlining the process of price calculation.
 
## Price Elasticity of Demand (New Cable Car Pricing):

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/0ba1a904-8fc2-4b92-835e-6546df58013d)

The page is designed to optimize pricing of the new cable car by evaluating how changes in price impact the quantity sold. This section features an interface allowing the selection of customer segments based on citizenship status and age group. The filtered dataset then informs a demand curve, visualized as a graph showing the relationship between price and quantity. The analysis identifies the Price Elasticity of Demand (PED) at various price levels, pinpointing where demand is most sensitive to price changes.
 
The identified "Closest PED" value, along with the corresponding price, guides the decision for setting prices. The data-driven approach of this tool ensures that pricing strategies are not based on intuition but on quantifiable metrics, allowing MFLG to make informed pricing decisions aligned with market dynamics.

# Evaluation of Dashboard Overtime

## Initial Wireframes

![image](https://github.com/limshihlersean/dsa3101_group_project/assets/156399432/9061cf6f-048a-415a-9c44-b551c0f39147)

When we were beginning to create our dashboard, our first draft features were also the same as our final product, Data Input Interface, Competitor Analysis Page and Price Optimised Page. We created the wireframe using Figma, to get a firsthand look of how the dashboard may look. 


For the Data Input Interface, we imagined a page that allows the user to view the datasets as and when needed. There will be a “Browse to Upload” button to click that allows you to select the desired file from your local device. In addition, you can delete the data that you do not wish to see in the dataset anymore.


For the Competitor Analysis Page, we wanted the users to easily view the existing competitors such as an overview of their products, their marketing strategies, pricing strategies. As such, we wanted to use a variety of visualizations such as bar charts (comparative pricing analysis), line graphs (dynamic pricing)  and pie charts (local discount and bundle discount proportions) to aid in the analysis. 


For the Price Optimised Page, we wanted an interactive page that allows users to filter various conditions such as seasonal monsoons, peak and off-peak seasons, time, and number of customers to simulate different scenarios. The optimized prices will appear based on the varying conditions. Users can choose to use this feature on the two types of cable cars, the current existing version or the new generation cable car. 

## Design Evolution

From there, we created six iterations of our dashboard and conducted five rounds of interview with two test users, in addition to one feedback session from the roadshow. This helped to gather thoughts and opinions on our dashboard. With each interview, the dashboard started to develop and change to form the high-fidelity design that we wanted in our dashboard.


As a lot of time was spent on creating our datasets, the frontend did not have much time left to build our dashboard. As such, the frontend team decided to try using Streamlit, a python library. The use of Streamlit removed the need for HTML, CSS, or JavaScript. With Streamlit, we were able to prototype and iterate over ideas quickly since it abstracted away much of the complexity of traditional web development. In addition, Streamlit seamlessly integrates with popular Python data libraries like Pandas, and Altair, allowing the team to create dynamic and interactive data visualizations with minimal code. 


## Interviewee Backgrounds:

Test User 1: User 1 is a Sales Manager in an Engineering Firm. He has experience using PowerBI and is in charge of setting sales goals in the company.

Test User 2: User 2 is a Computer Science Major Student. He has experience constructing dashboards, both front- and back-end. He has also interned as a business analyst.

## Dashboard Iteration Log

| Iteration | Date   | Development Details                                                                                                                                                                       | User Feedback and Reactions                                                                                                                                                                         |
|-----------|--------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **1: Basic Competitor Analysis Dashboard** | 1/4/24 | **Features Implemented:** The initial dashboard setup included a single Competitor Analysis Page.<br>**Technologies Used:** The visualization components were built using the pyplot library, yielding static graphics.<br>**Design Choices:** The page was limited to three basic visualizations to analyze competitor data. | **User 1:** Appreciated the aesthetic appeal (color usage) of the visualizations but criticized the lack of interactivity.<br>**User 2:** Expressed dissatisfaction with the static nature of graphs and absence of filtering capabilities for drilling down into specific data categories. He thought that pie chart was not a good visualization for Bundled Pricing and Local Pricing. |
| **2: Enhanced Interactivity and Filtering** | 5/4/24 | **Features Implemented:** A Price Optimised Page was added and we introduced a filtering function to customize graphs. We also changed the Bundle Pricing and Local Pricing to horizontal bar charts.<br>**Technologies Used:** We transitioned from pyplot to Altair for visualization to enable interactive data exploration. We also implemented the Streamlit library for dynamic, user-driven filtering.<br>**Design Choices:** The Competitor Analysis had four different visualizations and upgraded them to support interactive exploration. | **User 1:** Valued the new filtering functionality but noted issues with filter chaining where subsequent filters did not appropriately consider the context set by preceding filters.<br>**User 2:** Liked the interactivity but recommended adding a visualization to provide deeper insights into the competitive landscape overseas. |
| **3: Dashboard Expansion and Functional Refinement** | 11/4/24 | **Features Implemented:** We expanded to include four pages, adding specific Price Optimised pages for different cable car models and resolving previous filter issues. We also linked front and back end together using API. Finally, we added a Cable Car Analysis visualization (scatterplot) to competitor analysis.<br>**Technologies Used:** We further refined the use of Altair for increased visualization types.<br>**Design Choices:** We increased visualizations in the competitor analysis to five and corrected the filter dependency issues. | **User 1:** Liked the additional visualization but found the combined Data Input and Update page cluttered; suggested separation. He was impressed by how the change in visualizations was in real-time, even with use of API.<br>**User 2:** Praised the segregation of price optimization but echoed the need for clearer separation between data input and update functionalities. |
| **4: Structural Optimization** | 15/4/24 | **Features Implemented:** We introduced a more structured layout with five distinct pages: Input, Update, Competitor Analysis, Optimize, and PED.<br>**Technologies Used:** We enhanced data handling and user interface organization.<br>**Design Choices:** Each page was designed for specific functions to streamline user interactions and data management. | **User 1:** Approved of the new modular layout but suggested the addition of a home page to outline the dashboard’s purpose and navigation.<br>**User 2:** Reported formatting issues with decimal places and axis labeling in visualizations. He also found an error message that appeared when no categories were chosen for the visualization. |
| **5: Roadshow Refinement** | 17/4/24 | **Features Implemented:** We fixed the error message from the previous iteration and introduced a Home page during the roadshow.<br>**Technologies Used:** We continued use of Altair and Streamlit for enhanced user experience.<br>**Design Choices:** Unfortunately, we did not have the time to resolve formatting issues before the roadshow. | **General Feedback:** Roadshow users emphasized the need for accurate unit and decimal place formatting in visualizations, requests for a less cluttered Competitor Analysis page, and preferences for a darker theme to reduce visual strain. |
| **6: Final Implementation and Branding Alignment** | 18/4/24 | **Features Implemented:** We did a complete reorganization of the Competitor Analysis page and integrated MFLG’s branding colors into the dashboard.<br>**Technologies Used:** We also enhanced visual appeal and user interaction capabilities through select-to-view functionality for charts.<br>**Design Choices:** We adopted a dark theme to align with corporate branding and improved user comfort. We also standardized units and decimal places across all visualizations for consistency. | **Test Users:** The changes were well-received, highlighting a less confusing and more aesthetically pleasing user interface. They liked how we tried to embody MFLG’s corporate identity. |

