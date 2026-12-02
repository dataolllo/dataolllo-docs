# Combine two supplier CSVs and remove duplicates

Try the same workflow shown in the [50-second DataOlllo demo](https://www.dataolllo.com/), using fictional product data. No Shopify account, customer data, or AI API key is needed for this example.

## Sample files

- [Supplier A CSV](https://raw.githubusercontent.com/dataolllo/dataolllo-docs/main/examples/supplier-csv/supplier-a.csv) — 4 product rows
- [Supplier B CSV](https://raw.githubusercontent.com/dataolllo/dataolllo-docs/main/examples/supplier-csv/supplier-b.csv) — 4 product rows, including 2 rows that also appear in Supplier A
- [Expected clean CSV](https://raw.githubusercontent.com/dataolllo/dataolllo-docs/main/examples/supplier-csv/expected-clean.csv) — 6 unique product rows

If a file opens as text in your browser, use **Save As** to save it with a `.csv` extension.

## Run the workflow

1. Open both sample files in [DataOlllo](https://www.dataolllo.com/download).
2. Concatenate the tables by matching column names. This appends rows; it does not join the files on SKU. The result should have **8 data rows**.
3. Remove duplicates across all four columns: `sku`, `product`, `unit_price`, and `stock_quantity`. The result should have **6 data rows**. `SKU-1003` and `SKU-1004` should each appear once.
4. Export as CSV and compare with the expected result. Row order and decimal formatting may differ. Check whether your export includes an extra index column before handing it off.

This sample illustrates exact duplicates, not inventory reconciliation. If two rows share a SKU but have different prices or quantities, decide which source is authoritative before removing either row. The files are not a Shopify import template; check Shopify's required columns before importing your own data.
