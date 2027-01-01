# Capstone 3: East Region Sales Analysis with Power BI

A Power BI report on in-store sales for EmporiUm, a student bookstore. It covers the East region (New York and Connecticut, 20 stores) from January 2022 to December 2025.

## Links

- [Power BI report](https://app.powerbi.com/groups/me/reports/fcb0a362-503e-43b1-89fe-6ef8a17a036e/6a7f4276200ec9953072?experience=power-bi)
- [Presentation slides](Khan_Capstone3_Presentation.pptx)
- [10 Minute Presentation](https://drive.google.com/file/d/142SNwi6hmKvucv5_fX14mqR5J7ChkhJ/view?usp=drive_link)

## Steps

### 1. Load the data
- Loaded the sales Excel workbook: store sales, online sales, products, inventory categories, store locations, management team and shipper list
- Loaded the book list from a separate text file

### 2. Clean and transform
- Set the data types and promoted the headers in Power Query
- Replaced the errors in the store sales Category column by merging with the Products table
- Changed state abbreviations to full names
- Fixed book titles that were cut off at a comma
- Split the book list into title and author, and removed blank rows and extra columns
- Built separate tables for East region book sales
- Set up the relationships between tables

### 3. Create calculated columns, tables and measures
- **Table:** Calendar
- **Calculated columns:** Year, Month and Month Number in the Calendar table
- **Measures:** Total Store Revenue, Book Sales and Book Rank

### 4. Create visuals and publish
- Line chart of sales by month
- Column chart of sales by category
- Donut chart of sales by state
- Table of books with authors and sales
- Published the report to Power BI

## Key Takeaways (East region, in-store sales)

- The East made about $6.7M over four years
- 2025 sales were up 52% from 2024, and October 2025 was the best month at about $301K
- Technology & Accessories is 71% of sales, and Textbooks are second at 17%
- New York is 64% of sales and Connecticut is 36%
- The top general book is *Harry Potter and the Sorcerer's Stone* by J.K. Rowling

## Recommendation

Sell an accessory with every laptop and tablet, starting at the New York City and Rochester stores. The average sale dropped from $146 in 2024 to $127 in 2025, and accessories like headphones and chargers are only 5% of sales.

## Tools

Power BI Desktop, Power Query, DAX, Excel
