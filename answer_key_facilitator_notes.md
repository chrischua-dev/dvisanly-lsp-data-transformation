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

## Exercise 2: Smart campus energy log — numerical range categorisation
Dataset: `exercise2_campus_energy_transform.csv`

Scenario:
Facilities exported a campus energy log. Students need to transform the numerical `Energy_kWh` field into an `Energy Usage Band` so they can visualise energy readings by range instead of looking at raw numbers one by one.

Suggested transformations:
1. Create calculated field `Energy Usage Band` from the numerical value `Energy_kWh`:
   - `< 25` → Low
   - `25 to < 50` → Moderate
   - `50 to < 70` → High
   - `>= 70` → Very High
2. Plot count of records by `Energy Usage Band` using a bar chart.
3. Plot average `Energy_kWh` by `Energy Usage Band` to check whether the banding logic makes sense.
4. Optional extension: filter to `High` and `Very High`, then identify which locations appear most often.

Answer checks:
- Band counts: {'Low (<25 kWh)': 25, 'Moderate (25–49.9 kWh)': 36, 'High (50–69.9 kWh)': 24, 'Very High (70+ kWh)': 5}
- Average energy by band: {'Low (<25 kWh)': 17.77, 'Moderate (25–49.9 kWh)': 36.88, 'High (50–69.9 kWh)': 59.2, 'Very High (70+ kWh)': 73.78}
- Average operating hours by band: {'Low (<25 kWh)': 2.48, 'Moderate (25–49.9 kWh)': 2.28, 'High (50–69.9 kWh)': 2.08, 'Very High (70+ kWh)': 3.0}
- Most common band: Moderate (25–49.9 kWh) (36 readings)
- Highest average energy band: Very High (70+ kWh) (73.78 kWh)
- Top locations among High/Very High readings: [('Engineering Block', 6), ('Business School', 5), ('Sports Hall', 5)]
