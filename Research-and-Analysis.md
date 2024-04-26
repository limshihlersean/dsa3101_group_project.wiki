To gain a better understanding of competitors in the local and overseas market, as well as to understand the preference of the users, we performed a market research and a users research.

# Market Research
We collected information on both local and overseas competitors’ pricing strategies, product offerings, market positionings and how their prices have changed over time. This is to allow us to perform a comparative analysis to evaluate the competitors’ effective pricing strategies, evaluate these strategies and study their possible application to our website.

## Local Research
MFLG is Singapore’s only cable car provider and there are no other services that provide quite the same experience as MFLG’s cable cars. Whilst we cannot use other tourist attractions’ prices like Singapore Zoo and Gardens by the Bay for price prediction since they offer a completely different experience, duration, and service, analyzing pricing changes and strategies of these companies could still be extremely relevant and valuable for MFLG for a number of reasons:
1) They could be complementary goods. 
For example, a tourist visiting Universal Studios Singapore may choose to travel to Sentosa via MFLG’s cable cars. Analyzing pricing decisions of complementary goods can therefore be useful in estimating visitor demand, visitor willingness to pay, or perhaps even the possibility of exploring bundle deals together. 
2) They could be substitute goods. 
Whilst MFLG’s cable cars do not have extremely close substitutes that provide the same services, tourist attractions in Singapore are weak substitutes to each other. Analyzing pricing changes in substitute goods such as discounts or price drops may mean that MFLG should match price drops to avoid customers from choosing other attractions instead. 
3) Demand Dynamics
Since MFLG and other tourist attractions share a largely similar consumer pool, analyzing competitor prices can allow MFLG to understand the price sensitivities of their consumers. For example: If Gardens by The Bay increases prices by $5 and number of consumers remain relatively unchanged, this could possibly indicate to MFLG that their consumers are less price sensitive at that price range. While the price sensitivity of consumers to different attractions may vary, they still provide valuable insights on avenues that MFLG could explore to increase revenue.  

We have therefore found and tabulated the ala-carte and bundle prices of all local tourist attractions in Singapore for competitor analysis. The references are found under the ‘References’ tab of this Wiki page.

## Overseas Research
Since MFLG has the only cable car service in Singapore, we also looked into the overseas cable car attractions to understand their pricing strategies and allow MFLG to position itself competitively in the market. By analyzing how similar attractions in other countries price their ticket, we can help MFLG determine whether their pricing aligns with the industry standards and adjust accordingly to optimise their prices and remain competitive.

This overseas market research would allow for revenue optimisation. By benchmarking MFLG’s cable car against overseas competitors, we can identify pricing trends, demand patterns and pricing elasticity to set optimal ticket prices that balance revenue generation with visitor demand. Additionally, this overseas market analysis allows for strategic planning by the MFLG. Such research would help identify emerging market trends and anticipate changes in consumer behaviour, and also identify opportunities for innovation or differentiation in pricing strategies.

According to a Global Market Study on Cable Cars and Ropeways, the increase in public spending on leisure activities creates a need for modernised modes of transport in recreational activities and cable cars are expected to emerge as one of the solutions. The report also mentioned that the usage of glass cabins serves as a value addition in the cable cars (Persistent Market Research). This shows that the new SkyOrb cabins by MFLG has a competitive advantage since it has a futuristic design with glass-bottomed floors, making it the first in the world (Chin Soo Fang, 2024).

# Users Research
We have done some research to find out the preference of our users, through general sentiments from various sources online and also through interviews.

Firstly, users expressed a strong preference for interactive features and filtering capabilities in the dashboard. They also appreciated the ability to be able to customise the graphs and explore the data based on specific criteria. This would allow users to have an improved understanding of the visualisation, making it easier to observe patterns, trends and outliers, which might go unnoticed in a static graph (Dutta). 

Secondly, users also valued real-time updates and changes in the visualizations, especially when they are applying a filter or making adjustments to the data inputs. The ability to see the changes and visualise their data dynamically contributes to a more engaging user experience. Additionally, this could lead to an enhanced decision-making process. The real-time updates would make it easier for users to identify behaviours and potentially predict the direction the trend would take in the future (Dutta).

Thirdly, users also highlighted the importance of aesthetic appeal in the dashboard design. Users expressed their appreciation for visually appealing graphics and colour choices, as well as the adoption of a darker theme to reduce the strain on their eyes and to align with the corporate branding.

Lastly, users expressed the need for a clear and organised layout. This includes distinct pages for different functions such as pages to input data, competitor analysis and price optimisation. They also suggested separate functionalities to reduce the clutter and increase the amount of visualisations on a page. 

# Model Research

Machine learning algorithms are among the most highly used techniques to analyze historical pricing data and predict optimal prices. Developed machine learning algorithms are able to learn patterns from data while continuously incorporating new information, staying up to date with the newest trends and demands. Machine learning algorithms have shown impressive results in the field of price optimization, hence our decision to use them for this purpose.

Over the years, hundreds, if not thousands, of machine learning models have been developed and implemented for a variety of purposes, from classification to dimensionality reduction. It was therefore imperative for us to choose the machine learning algorithm that best tailored to the dataset we had and our intended purpose. We conducted extensive research on some of the most popular machine learning methods and evaluated their performance in various aspects. Some of the most important aspects we considered include: ability to deal with categorical data (since we had many; age, citizenship, presence of snow, city/nature trail, etc.), robustness (how prone the model is to overfitting since we did not have an extremely large dataset), and overall accuracy. Considering these three factors and comparing them with other commonly used machine learning algorithms for price optimization, we decided to choose CatBoost due to its excellent performance in numerous studies in these categories.

### Comparison of Commonly Used Machine Learning Algorithms for Price Optimization

| Models                           | Ability to Handle Categorical Data                                | Robustness                                                                 | Accuracy                                       |
|----------------------------------|--------------------------------------------------------------------|----------------------------------------------------------------------------|------------------------------------------------|
| **XGBoost**                      | Can handle categorical data, but typically requires preprocessing | Prone to overfitting if not properly tuned                                 | High predictive accuracy                       |
| **CatBoost**                     | Specifically designed to handle categorical data without much preprocessing | Built-in regularization techniques to handle overfitting, especially in categorical data | High accuracy, especially for categorical data |
| **Random Forest Regression**     | Can handle categorical data by treating each category as a separate feature split, but usually requires additional preprocessing | Known to perform well due to ensemble learning and randomness in tree construction | High accuracy across different datasets        |
| **Gradient Boosting Regression** | Can handle categorical data, but typically requires preprocessing which may increase dimensionality | Prone to overfitting if not properly tuned                                 | High Predictive accuracy                       |
| **Support Vector Regression**    | Requires numerical input and does not handle categorical data well. Requires preprocessing which may increase dimensionality | Handles overfitting well, especially with proper regularization techniques | High predictive accuracy, especially in high dimensionality situations |
| **Autoregressive Integrated Moving Average** | Designed for time series data and does not handle categorical data well. Requires preprocessing which may increase dimensionality | Handles overfitting well, especially with appropriate parameters | High accuracy in time-series forecasting tasks |
