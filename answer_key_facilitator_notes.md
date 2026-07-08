# LSP Data Transformation - Answer Key / Facilitation Notes

Generated for DVISANLY Lab 6 revision.

## Exercise 1: Student contacts messy data
Dataset: `exercise1_student_contacts_messy.csv`

Suggested transformations:
1. Rename `Col0` to `Name`.
2. Group placeholder emergency-contact values as `None`.
3. Convert `completion_rate` from string with `%` to numeric percentage.
4. Optional KNIME flow: Rule Engine creates a flag/cleaned contact column; Row Filter removes rows flagged `to delete` if practising filtering.

Answer checks:
- Rows: 30
- Placeholder/no-contact values after grouping: 21
- Rows with usable phone contact after filtering placeholders: 9

## Exercise 2: Purchase history transformation
Dataset: `exercise2_purchase_history_transform.csv`

Suggested transformations:
1. Create calculated field `Product Category` from first two characters of `Product_ID`.
2. Aggregate by Customer_ID for total spend and total quantity.
3. Aggregate by Product Category for count/average price.

Answer checks:
- Top 3 customers by total spend: [('CST00012', 22783), ('CST00007', 22595), ('CST00003', 17998)]
- Top 3 customers by quantity purchased: [('CST00012', 33), ('CST00007', 28), ('CST00003', 25)]
- Product category counts: {'SK Group': 35, 'FM Group': 20, 'JS Group': 23, 'TF Group': 18}
- Average price by category: {'SK Group': 698.94, 'FM Group': 1212.1, 'JS Group': 449.35, 'TF Group': 905.94}
- Highest average price category: ('FM Group', 1212.1)
