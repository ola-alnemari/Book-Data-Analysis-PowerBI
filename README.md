# Book Inventory Dashboard (Power BI)

An interactive Power BI dashboard for exploring book stock and pricing by genre, language, and publisher.

![Book Inventory Dashboard](images/dashboard.png)

## About the data

The dataset is **synthetic**. It was generated for practice, so the results do not describe real books or publishers.

| | |
| :--- | :--- |
| Records | 1,000 |
| Columns | 10 (title, author, publication date, ID, genre, publisher, language, price, availability, quantity in stock) |
| Languages | 8 |
| Genres | 10 |
| Publishers | 16 |

## What the dashboard shows

- **KPI cards:** total stock, average price, and number of titles
- **Stock by language:** share of total stock for each language
- **Price by publisher:** average price for each publisher
- **Slicers:** genre, language, availability, and price range

## Results

| Metric | Value |
| :--- | :--- |
| Title count (records) | 1,000 |
| Total stock | 76,800 |
| Average price | 50.31 |

These figures cover all records, with no filters applied. They change when a slicer is used.

Japanese titles hold the most stock (11,532 units), and Scholastic has the highest average price (58.12).

## Tools

- **Power BI Desktop:** data import, visuals, and slicers
- **Power Query:** header and data type setup
- **Excel:** source data

## Files

- `Book_Data_Analysis.pbix`: the Power BI report
- `books_data.xlsx`: the source dataset
- `images/dashboard.png`: dashboard screenshot
