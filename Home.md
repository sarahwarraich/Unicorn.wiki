Welcome to the Unicorn wiki!
Mini Project: Unicorn ecommerce Portal


Part1: Analysis in SQL
Please find all work related to SQL findings in the following Google Colab notebook.
Unicorn_Project_SQL.ipynb . Bonus Query CSV Bonus_query_Unicorn
Part2: Analysis in Google Sheets.
Please find all work related to GS findings in the following link.Optional part is also done by duplicating the
main_data sheet with the name of optional_3_4_data sheet.Sheet names are referring to each Question
number. Unicorn dataset .Find further details at UNICORN spreadsheet
Part3: Getting Insights with Tableau
Created a Tableau Story to show the company's yearly KPI values and comparisons and then presentation of
analysis of business questions.
Audience: Chief Finance Officer and Marketing Executives.
Dashboard1: Explaining all yearly KPI values and comparisons.

● Sales
● Profit

● Number of Orders
● State wise Profit

Dashboard 2&3: Presenting the Business Problem: “Reason for Fall of Profit throughout the years from
2017 to 2018 while the number of Orders is growing”.
Prediction:
● The UNICORN profit growth rate as percentage increased enormously from 2015 to 2016.
However, that trend was not maintained in the subsequent years i.e. the profit growth rate was
stagnant between 2016 and 2017, and even went down in 2018. However, the number of ordered
items increased linearly in the same period.Some Machine data can be an outlier.
● High discounts mostly starting from 50% to 80% on the products of Furniture, Office Supplies leads to
negative profit. Data shows discount and profit inversely proportional in 2018.
Assumptions:As data belongs to the USA so the currency is USD $. After going through data in DB and csv,
data is already cleaned.However there were some outliers in the profit column for some products.
Missing Information:No data given for delayed shipment or returned orders. 4 Missing Orders in CSV hence
details are also not present
Recommendation:After thorough analysis as explained in Dashboard we recommend to:
● Revise policy of discounts for products of subcategories
○ ‘Machines’ ○ ‘Binders’ ○ ‘Tables’
● We should focus on Technology products of Sub Category
○ ‘Phones’ ○ ‘Accessories’
