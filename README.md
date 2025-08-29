# Credit_Card_Financial_Dashboard-
Power bi dashboard
Projective Objective:
To design and implement a robust weekly credit card dashboard that:
1.Highlights key performance metrics
2.Identifies emerging trends in credit card operations
3.Helps stakeholders monitor and track activities efficiently
4.Enables data-driven decision making through analysis 
Dataset: Financial dataset
Steps:
1.Import data to SQL database Prepare csv file then Create tables in SQL 
  and import csv file into SQL
2. Dax Queries like: WEEKNUM('ccdb cc_detail'[Week_Start_Date])
                     Revenue = 'ccdb cc_detail'[Annual_Fees] + 'ccdb cc_detail'[Total_Trans_Amt] +'ccdb cc_detail'[Interest_Earned]                     
