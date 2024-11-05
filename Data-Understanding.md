# Data Sources and collection methods
* [GitHub - Leangonplu/Ecommerce_Customer_Churn_Analysis_and_Prediction: Ecommerce Customer Churn Analysis and Prediction](https://github.com/Leangonplu/Ecommerce_Customer_Churn_Analysis_and_Prediction)
* [🛒 E-commerce Customer Data For Behavior Analysis | Kaggle](https://www.kaggle.com/datasets/shriyashjagtap/e-commerce-customer-for-behavior-analysis)
* [E-commerce multichannel direct messaging 2021-2023 (kaggle.com)](https://www.kaggle.com/datasets/mkechinov/direct-messaging/data)
* Amazon Sales Dataset. (2023, January 17). Kaggle. https://www.kaggle.com/datasets/karkavelrajaj/amazon-sales-dataset
* Amazon Products Sales Dataset 2023. (2023, March 26). Kaggle. https://www.kaggle.com/datasets/lokeshparab/amazon-products-dataset?select=Clothing.csv


# Data Dictionary

## Customer Data

This table describes the attributes related to customer information.

## Customer Metrics Table

| Column Name                      | Description                                           | Type    |
|----------------------------------|-------------------------------------------------------|---------|
| CustomerID                       | Unique customer ID                                    | int64   |
| Churn                            | Churn Flag                                           | int64   |
| Tenure                           | Tenure of customer in organization                   | float64 |
| PreferredLoginDevice             | Preferred login device of customer                   | object  |
| CityTier                         | City tier                                            | int64   |
| WarehouseToHome                  | Distance between warehouse and home of customer      | float64 |
| PreferredPaymentMode             | Preferred payment method of customer                  | object  |
| Gender                           | Gender of customer                                    | object  |
| HourSpendOnApp                  | Number of hours spent on mobile application or website | float64 |
| NumberOfDeviceRegistered         | Total number of devices registered for customer      | int64   |
| PreferedOrderCat                 | Preferred order category of customer in last month   | object  |
| SatisfactionScore                | Satisfaction score of customer on service            | int64   |
| MaritalStatus                    | Marital status of customer                            | object  |
| NumberOfAddress                  | Total number of addresses added for customer         | int64   |
| Complain                         | Any complaints raised in the last month              | int64   |
| OrderAmountHikeFromlastYear     | Percentage increase in orders from last year         | float64 |
| CouponUsed                       | Total number of coupons used in the last month       | float64 |
| OrderCount                       | Total number of orders placed in the last month      | float64 |
| DaySinceLastOrder                | Days since the last order by customer                | float64 |
| CashbackAmount                   | Average cashback in the last month                   | float64 |


# Initial data exploration finds

## Customer Dataset
- Unbalanced Churn Values: Churn values are imbalanced, which may require resampling techniques.
- Handling Missing Values: Skewed distribution of features with missing values and possible gaps in data collection for new customers might make it better to replace these missing values with 0.


# Data Quality assessment

## Customer Data
- Missing Values: 
  - Tenure: 0.05% missing
  - HourSpendOnApp: 0.05% missing
  - CouponUsed: 0.05% missing 

- Duplicates: 0 duplicate records found

