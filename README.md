# AdventureWorks Power BI Sales Analysis

End-to-end Power BI project analyzing AdventureWorks sales performance through data preparation, data modeling, DAX, and interactive dashboards. Built from raw CSV files for a fictional global company that manufactures cycling equipment and accessories.

## Business Questions

1. How are sales, revenue, profit, and returns trending over time?
2. Which regions perform best, and which are lagging?
3. Which products and categories drive profit, and which have high return rates?
4. Who are the highest-value customers, and what do they buy?

## Tools

- Power BI Desktop (Power Query, data modeling, DAX, report design)
- Source data: AdventureWorks raw CSV files
- Based on the course *Microsoft Power BI Desktop for Business Intelligence* (Maven Analytics), with additional project work and documentation

## Stage 1: Connecting and Shaping Data (Power Query)

Connected to the raw CSV files with Power Query, cleaned and transformed each table, and prepared them for data modeling.

### Product Lookup

- Promoted headers and assigned appropriate data types.
- Converted `ProductCost` and `ProductPrice` to currency.
- Removed the unnecessary `ProductSize` column.
- Extracted the text before the second dash in `ProductSKU` to create `SKU Type`.
- Replaced `0` with `NA` in `ProductStyle`.
- Created a `Discount Price` column: `ProductPrice` multiplied by 0.9 (a 10% discount).

### Product Categories and Subcategories Lookup

- Connected to both CSV files, promoted headers, and assigned data types to the keys and descriptive columns.

### Customer Lookup

- Assigned data types to all 13 columns.
- Removed rows with errors in `CustomerKey` and filtered out blank keys.
- Standardized capitalization in prefix, first name, and last name.
- Created a combined `Full Name` column.
- Extracted and standardized the email domain into a `Domain Name` column.

### Territory Lookup

- Connected to the territory CSV file, promoted headers, and assigned data types to the territory key and geographic columns.

### Calendar Lookup

- Set `Date` as a date type and added day name, start of week (Monday), start of month, and start of quarter columns.

### Rolling Calendar

- Generated a dynamic date table with Power Query M and `List.Dates`, from a fixed start date up to the current date, so it grows automatically on every refresh.
- Added year, month number, month name, and start of month, quarter, and year columns.

### Sales Data (combine files from a folder)

- Connected to a folder of sales files (one file per year, covering January 1, 2020 to June 30, 2022) using the Folder connector and a custom transformation function.
- Filtered hidden files, combined the data, and expanded the resulting table.
- Assigned data types to all eight columns and removed the temporary `Source.Name` column.

**Key benefit:** a new sales file with the same structure can be added to the folder and is included automatically on refresh, without editing the query. Combining individual CSVs by hand would break every time the set of files changed.
