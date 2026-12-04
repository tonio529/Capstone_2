# Capstone 2 - Business Analysis Using Python

By Antonio Harrell
Year Up United - Data Analyst Program, Week 8

## What this project is about

For this capstone I'm working with sales data from EmporiUm, a student bookstore chain that sells books, tech stuff, art supplies, clothes and other things. A marketing manager wanted me to compare sales in my two territories and tell them where they should put their marketing money next quarter.

I did everything in a Jupyter Notebook using Python so you can follow along step by step, from loading the data all the way to my recommendation.

## My territories

I got **Colorado** and **Maryland**.

- **Colorado** - managed by Jim Heck, 18 stores (Store IDs 701-718)
- **Maryland** - managed by Shruti Reddy, 9 stores (Store IDs 731-739)

## Questions I answered

1. Who are the territory managers, and what stores and cities are in each territory?
2. What's the monthly in-store revenue for each territory?
3. How do the stores rank, and which ones are doing the best?
4. Who are the top rewards customers in each territory?
5. How many transactions and how much revenue does each product category bring in each month? Where's there room to grow?
6. Where should marketing focus next quarter?

## The data

There are 5 CSV files:

- `StoreSales.csv` - all the in-store sales from 2022 to 2025
- `StoreDetail.csv` - store info like city, state, manager and region
- `Products.csv` - product names and their category IDs
- `ProductCategories.csv` - the category and subcategory names
- `customer_list.csv` - the rewards members

To connect them I used Store ID, Prod Num, CategoryID, and RewardsID = cust_id.
## Capstone 2 Slides
[EmporiUm.Sales.Territory.Analysis.Presentation.pdf](https://github.com/user-attachments/files/35841795/EmporiUm.Sales.Territory.Analysis.Presentation.pdf)
## capstone 2 video review 
https://github.com/user-attachments/assets/f696c718-1117-409e-9e47-248e3f127db4


