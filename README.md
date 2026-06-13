# Customer Churn Analysis

I analysed a customer dataset to calculate the overall churn rate, identify the types of customers most likely to leave the service, and suggest ways to improve customer retention.

## Tools Used

* Google Sheets
* Filters
* Find and Replace
* Data validation
* Data grouping
* Formulas such as `IF`, `COUNTIF`, and `COUNTIFS`

## Dataset Overview

The final dataset consists of 119 customer records. It includes information such as:

* Customer age and gender
* Customer tenure in months
* Plan and contract type
* Monthly charges
* Number of support tickets
* Payment method
* Internet service
* Auto-pay status
* City and customer segment
* Churn status

## Data Cleaning

Before starting the analysis, I performed basic data cleaning to make the dataset consistent, reliable, and easier to analyse.

The following steps were carried out:

* Kept the `Raw_Data` sheet unchanged for reference.
* Created a copy of the raw dataset in the `Cleaned_Data` sheet.
* Identified and removed duplicate customer records using `Customer_ID`.
* Standardised text columns using `TRIM`, `PROPER`, filters, and Find and Replace.
* Checked numeric columns for blank, negative, or invalid values.
* Standardised categories such as plan type, contract type, payment method, internet service, city, and customer segment.
* Ensured that the `Churn` column contained only `Yes` or `No`.
* Created a `Final_Cleaned_Data` sheet containing the cleaned values used for analysis.

## Helper Columns Created

I created additional columns to make comparison and analysis easier:

* `Tenure_Group`: Classified customers as New, Mid-term, or Long-term customers.
* `Charge_Group`: Classified customers into Low, Medium, or High monthly charge groups.
* `Support_Ticket_Group`: Classified customers according to Low, Medium, or High support activity.
* `Churn_Flag`: Converted churn values into numbers, where `Yes = 1` and `No = 0`.

## Analysis Performed

I calculated the overall churn rate and compared customer churn across different categories:

* Churn by contract type
* Churn by tenure group
* Churn by monthly charge group
* Churn by support ticket group
* Churn by plan type

The analysis was performed using formulas such as `COUNTIF` and `COUNTIFS`.

## Key Findings

* The overall churn rate was **43.70%**.
* Monthly contract customers had the highest churn rate at **52.38%**.
* New customers had the highest churn rate at **75.00%**.
* Long-term customers had the lowest churn rate at **33.82%**.
* Customers with a high number of support tickets had a churn rate of **65.00%**.
* Customers in the low-charge group had the highest churn rate at **53.33%**.
* Basic plan customers had the highest churn rate at **47.17%**.
* Standard plan customers had the lowest churn rate at **38.24%**.

## Business Recommendations

Based on the analysis, the following actions may help reduce customer churn:

* Improve onboarding and first-month support for new customers.
* Encourage monthly customers to switch to quarterly or yearly contracts through discounts or loyalty benefits.
* Improve customer support response time and issue resolution.
* Review the features and value provided in the Basic plan.
* Offer loyalty benefits to customers who stay for longer periods.
* Study the Standard plan to understand why its customers show better retention.

## Sheets Included

* `Raw_Data`: Original dataset before cleaning
* `Cleaned_Data`: Working sheet used during the cleaning process
* `Final_Cleaned_Data`: Final cleaned dataset used for analysis
* `Churn_Analysis`: Churn calculations and comparison tables
* `Insights`: Main observations, business meaning, and recommendations
* `Data_Dictionary`: Description of each column and its valid values
* `Analysis_Guide`: Steps followed during data cleaning and analysis

## Outcome

The project helped identify the customer groups most likely to churn. The analysis showed that new customers, monthly contract users, and customers with a high number of support tickets require the most attention.

The findings can help a business improve customer experience, resolve complaints faster, and design better retention strategies.
