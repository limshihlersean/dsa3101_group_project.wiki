# Timeline and Milestones

**Start Date:** 18 March 2024 (Week 9)  
**End Date:** 19 April 2024 (Week 13)

1. **Data Collection Completion:** Gathered all necessary data on competitor pricing, market trends, and customer preferences, ensuring a solid foundation for analysis. (Week 10)
2. **Development of Analytical Tools:** Completed the development of simple analytical tools for competitor analysis, capable of basic data comparison and visualization. (Mid-Week 11)
3. **Prototype Machine Learning Model:** Created an initial prototype of the machine learning model using collected data and tested its predictive accuracy. (End-Week 11)
4. **Dashboard Interface Launch:** Launched a user-friendly dashboard interface that allows MFLG's team to view competitor analysis, pricing recommendations, and insights derived from the machine learning model. (Mid-Week 12)
5. **Final Presentation and Handover:** Presented the completed project, including all tools and dashboards, and completed handover documents on its use. (Week 13)

# Risks and Mitigation

**Risk 1:** There are technical complexities when it came to using the dashboard (e.g., they may not understand what inputs to change in the price optimization page/do not understand how to upload and update datasets)  
**Mitigation Strategy:** To ensure the dashboard is user-friendly, we will conduct beta tests with users, gather feedback, and readjust the dashboard. This will aid in simplifying the dashboard interaction for MFLG's decision-makers, reducing the reliance on technical expertise.

**Risk 2:** We lacked publicly available data on the company and competitors’ pricing due to privacy issues, which may potentially affect the way our features are implemented.  
**Mitigation Strategy:** In instances where data on overseas and local competitors were not readily available through manual scraping efforts, we made informed assumptions. The assumptions were based on industry knowledge and available market insights to ensure our dataset remained robust and comprehensive.

## Case Study: Impact of Limited Data

The scarcity of data points forced the project team to rely on a smaller sample than desired for model training and validation. This limitation potentially weakens the model’s predictive power and generalizability to broader applications. Furthermore, the need to infer or impute missing data values can amplify existing data biases, skewing the analysis further and leading to less reliable results.

**Assumptions Made:**
- **Data Representativeness:** It was assumed that the available data sufficiently represents the larger population or phenomenon under study, even though this may not be the case.
- **Missing Data Imputation:** Where data was missing, values were imputed based on the mean or median of the dataset, assuming that these missing values follow the same distribution as the observed data.

**To mitigate the risks posed by limited data, the following strategies were proposed:**
- **Data Augmentation:** Employ techniques such as data synthesis or oversampling to increase the effective size of the dataset without compromising the integrity of the analysis.
- **Robustness Checks:** Implement sensitivity analyses to understand how different assumptions about the missing data affect the outcomes. This will provide insights into how changes in the data or its interpretation could influence the results.
- **Advanced Imputation Techniques:** Utilize more sophisticated data imputation methods, such as regression imputation or k-nearest neighbors, which may offer more accurate substitutes for missing values than simple mean or median imputation.

**Future Recommendations**
It is recommended for future projects to prioritize the acquisition of more comprehensive datasets and explore partnerships or alternative data sources that could enrich the available data pool. Additionally, ongoing evaluation of the data quality and its suitability for various analytical purposes should be institutionalized as part of the project lifecycle.

# Resource Allocation

Within our team, we adopted a collaborative approach to ensure the seamless integration of features across our dashboard. Each feature was assigned joint ownership by a designated pair of front-end and back-end developers. This dual-responsibility model facilitated cross-functional synergy and streamlined feature development. For tasks specific to either front-end or back-end development, we meticulously distributed responsibilities among the respective subteams to balance the workload and leverage specialized skills effectively.

**Team Members and Tasks:**

| S/N | Task                | Members                                            |
|-----|---------------------|----------------------------------------------------|
| 1   | Data Collection     | Back-end Team (Everyone)                           |
| 2   | Home Page           | Jheong Rong Yan                                    |
| 3   | Upload/Update Pages | Jheong Rong Yan / Amanda Isabelle                  |
| 4   | Competitor Analysis Page | Lim Shih Ler, Sean / Louise Tan Xuan Zhi      |
| 5   | Optimise Page       | Hung Yun Xuan / Ong Yi Sheng Geoff                 |
| 6   | Price Elasticity of Demand Page | Ko Minjae / James Teo Lee Chen         |
| 7   | Database Creation   | Louise Tan Xuan Zhi                                |
| 8   | API                 | Jheong Rong Yan, Ko Minjae / Amanda Isabelle, Louise Tan Xuan Zhi |
| 9   | Dockerisation       | Lim Shih Ler, Sean / Ong Yi Sheng Geoff            |
| 10  | User Interview      | Front-end Team (Everyone)                          |
| 11  | Deployment          | Ong Yi Sheng Geoff                                 |
| 12  | Handover Documents  | Front-end and Back-end Team (Everyone)             |
