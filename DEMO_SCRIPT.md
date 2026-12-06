# Demo video script (target 2:45, max 3:00)

Record with OBS / Win+G / Zoom (screen + voice). Start with sample_results.csv copied to results.csv.

| Time | On screen | Say |
|---|---|---|
| 0:00-0:15 | Title slide or app open | Names, roll numbers, "Scenario 5: Student Result Management System, Java Swing" |
| 0:15-0:35 | Table with 6 records, point at summary bar | Records load from CSV; summary shows count, average, pass rate |
| 0:35-1:05 | CREATE: enter 23P-0600 / Zara Malik / CS3001 / sem 5 / 33 / 48, click Add | Total and grade are computed automatically (A) and the table updates |
| 1:05-1:30 | VALIDATION: roll "abc", name "Z4ra", sessional 45, final blank, click Add. Then try the duplicate 23P-0600 + CS3001 | Shows all errors together; duplicates are blocked |
| 1:30-1:55 | READ: type "SE2004" in search, then clear it | Live filtering by roll no, name or course |
| 1:55-2:20 | UPDATE: click a row, change final marks, click Update (roll and course are locked) | Grade is recalculated |
| 2:20-2:40 | DELETE: select row, Delete, confirm | Confirmation dialog protects against accidents |
| 2:40-3:00 | Close and reopen app | Data persisted; mention layers + design principles |
