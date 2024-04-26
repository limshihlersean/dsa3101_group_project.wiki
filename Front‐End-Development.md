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