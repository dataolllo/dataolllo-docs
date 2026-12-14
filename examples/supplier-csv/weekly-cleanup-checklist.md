# Clean weekly supplier CSV exports without hiding SKU conflicts

When two suppliers send weekly exports, the same SKU can show up for two different reasons: a row was copied twice, or two sources report different prices or stock. Those cases need different treatment.

## A repeatable pre-import check

1. **Keep the originals.** Save the source files with their supplier and export date. Agree on column names, currency, units, and whether a row represents a SKU, a supplier-SKU pair, or stock at a specific location.
2. **Append by column name.** Count rows before and after. The combined row count should match the sum of the inputs before you remove any records. Treat SKUs as text so leading zeros are preserved.
3. **Remove only exact duplicates at the intended level.** If the same-looking records represent different inventory locations or suppliers, include those fields in the comparison. Keep a copy of the appended data for traceability.
4. **Review conflicts separately.** Group the remaining records by the intended key and look for keys with more than one row. If two records for the same key disagree, write down the field, both reported values, and who will verify the authoritative source. Do not silently pick the most recent row unless the business rule explicitly says to.
5. **Log the counts and export.** Record input rows, appended rows, exact duplicates removed, remaining rows, and unresolved keys. Save the workflow and reuse it on files with the same structure. Review the destination’s required columns before importing.

## Check your result with sample files

Use the [two fictional supplier exports and expected output](README.md): four rows plus four rows, eight after appending and six after removing two exact duplicates.

**Try a conflict by hand:** In a copy of either input, change the price on one of the two otherwise-identical pairs. Append both sources again. Only one exact duplicate should now disappear: you should have **seven rows**, with both prices still present for the changed SKU. No price should be selected automatically.

You can do the exercise in your current spreadsheet tool. To run core file operations locally and save the cleanup for next week, [download DataOlllo](https://www.dataolllo.com/download?utm_source=github&utm_medium=referral&utm_campaign=weekly_supplier_csv). The exercise does not require cloud AI.
