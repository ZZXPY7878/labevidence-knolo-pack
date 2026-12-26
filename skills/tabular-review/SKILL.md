---
name: lab-table-review
description: Evidence-first validation of small structured spreadsheets, including blanks, formula boundaries, and a synthetic fixture.
---
# Validate a small handover table

Explicitly describe units. Treat missing values as missing rather than zero unless the specification says otherwise. Use identifiers to link records, not visible row numbers. Separate inputs from calculated columns. Test first, middle, last, and next empty record; verify one interactive input edit causes the required downstream result to change. Restore temporary edits or use a disposable copy.

A computed example is not a proof of behavior in another spreadsheet engine; identify the engine used and verify the exported artifact there when available.

The original synthetic fixture LAB-DEMO-17 has these rows (currency-like units are fictional):
- A-01: expected=120, received=100
- A-02: expected=80, received=80
- A-03: expected=50, received=0

Expected total: 250. Received total: 180. Outstanding total: 70. The two outstanding rows are A-01 and A-03. If A-03 received becomes 50, outstanding is 20 and only A-01 remains outstanding.

Do not infer any real payment occurred from these sample values. They are reproducibility fixtures, not bank or account records. A report may claim arithmetic VERIFIED only when those expected figures were computed from actual input rows and the edit check has passed.
