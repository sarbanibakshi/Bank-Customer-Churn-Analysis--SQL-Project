# Bank-Customer-Churn-Analysis--SQL-Project

The project focuses on analyzing customer data to understand why customers leave, which segments are most at risk, and how retention performance can be monitored through key metrics.


## Objectives:

* Measure overall customer churn and retention health

* Identify demographic, geographic, and behavioral drivers of churn

* Segment customers into risk categories for targeted intervention


## Dataset Description:

The dataset contains banking customer information, including demographic details, financial indicators, and engagement signals. Each record represents an individual customer and their current churn status.

Key data categories include:

* Customer demographics (age, gender, geography)
* Account and product information (number of products, balance, credit card ownership)
* Engagement indicators (activity status, tenure)
* Financial indicators (credit score, estimated salary)
* Churn outcome (whether the customer exited the bank)


## Key Areas of Analysis: 

1. Overall Churn & Retention Health- The first step is understanding the overall churn rate across the customer base. This provides a baseline against which all segment-level churn rates are compared and helps assess whether retention is improving or declining.

2. Demographic Analysis- Customer churn is analyzed across demographic dimensions to identify patterns such as:

* Differences in churn behavior by age group
* Churn variations between male and female customers
* Regional churn trends across France, Germany, and Spain

This analysis helps uncover whether specific demographic groups are disproportionately represented among churned customers.

3. Geographic Churn Patterns- Geographic segmentation highlights regional differences in customer behavior. Certain locations show consistently higher churn rates, indicating potential gaps in service quality, product alignment, or customer expectations in those regions.

4. Product & Engagement Behavior- Customer engagement and product ownership are critical indicators of retention health. The analysis examines:

* Churn differences between single-product and multi-product customers
* The relationship between customer activity status and churn
* The impact of zero vs positive account balances on churn likelihood

5. Tenure & Lifecycle Analysis- Customers are segmented based on how long they have been with the bank to understand churn across the customer lifecycle. Early-tenure churn is analyzed separately, as it often points to onboarding or product-fit issues.

6. Financial Attribute Analysis- Financial indicators such as credit score and estimated salary are explored to determine whether higher-value customers behave differently in terms of churn. Salary segmentation is used to test whether income level alone is a meaningful churn predictor.

# Based on combined demographic, geographic, and behavioral patterns, customers are categorized into risk profiles:

* Very High Risk – Older, inactive, single-product customers in high-churn regions

* High Risk – Customers meeting one or more major churn risk conditions

* Low Risk – Engaged, multi-product customers with longer tenure

This segmentation enables targeted retention strategies rather than one-size-fits-all interventions.

# To support leadership decision-making, the following KPIs are defined:

* Overall Customer Churn Rate
* Early-Tenure Churn Rate
* Active Customer Retention Rate
* Multi-Product Customer Retention Rate
* High-Risk Segment Churn Rate


## Key Insights:

* Older customers (50+) exhibit significantly higher churn rates
* Inactive customers are far more likely to churn than active customers
* Single-product ownership strongly correlates with higher churn
* Certain geographies show consistently elevated churn risk
* Salary alone is not a strong predictor of churn compared to engagement and product usage

## Business Recommendations

* Prioritize retention efforts for inactive and single-product customers

* Improve onboarding and engagement for early-tenure customers

* Develop region-specific strategies for high-churn geographies

* Encourage product cross-sell to increase customer stickiness
