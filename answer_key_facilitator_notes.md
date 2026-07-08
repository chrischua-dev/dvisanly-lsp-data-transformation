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

## Exercise 2: Smart campus energy log
Dataset: `exercise2_campus_energy_transform.csv`

Scenario:
Facilities exported a campus energy log. The `Meter_ID` field contains a prefix, but there is no explicit equipment category field. Students must transform the data before meaningful category-level analysis is possible.

Suggested transformations:
1. Create calculated field `Equipment Category` from the first two characters of `Meter_ID`:
   - AC → Air-conditioning
   - LT → Lighting
   - PC → Computer / plug load
   - EV → EV charging
2. Aggregate `Energy_kWh` by Equipment Category to find the highest total energy use.
3. Aggregate `Energy_kWh` by Location to find the top 3 locations.
4. Calculate the average `Energy_kWh` per reading by Equipment Category.

Answer checks:
- Equipment category counts: {'Computer / plug load': 25, 'Air-conditioning': 30, 'EV charging': 13, 'Lighting': 22}
- Total energy by category: {'Computer / plug load': 822.4, 'Air-conditioning': 1755.0, 'EV charging': 601.7, 'Lighting': 382.6}
- Highest total energy category: Air-conditioning (1755.0 kWh)
- Top 3 locations by total energy: [('Engineering Block', 659.4), ('Sports Hall', 502.7), ('Auditorium', 494.3)]
- Average energy per reading by category: {'Computer / plug load': 32.9, 'Air-conditioning': 58.5, 'EV charging': 46.28, 'Lighting': 17.39}
- Highest average energy per reading category: Air-conditioning (58.5 kWh)
