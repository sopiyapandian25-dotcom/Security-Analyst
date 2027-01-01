# Swynex Security Analyst Internship — Task 03

**Assignment:** Review intentionally vulnerable lab

## Project purpose
This project reviews the supplied fictional practice observations and records defensive findings. It is a simulated, authorized lab exercise, not a real client assessment.

## Project contents
- `input/practice-data.csv` — original supplied practice input (24 records, 6 fields).
- `input/data-dictionary.csv` — supplied field descriptions.
- `validation/validation-template.csv` — original supplied validation template.
- `validation/validation-results.csv` — completed validation cases.
- `output/defensive-findings.csv` — required defensive findings.
- `Security_Analysis_Task03.xlsx` — workbook with Overview, Raw Data, Data Dictionary, Summary, Defensive Findings and Validation sheets.
- `report/Security-Report.pdf` — concise report.
- `evidence/` — test notes supporting the validation results.
- `reference_docs/` — supplied task brief, learning guide and submission checklist.

## Tools and method
The supplied CSV files were inspected as tabular data. The project workbook and output tables preserve the original field names and event IDs. Summary counts were calculated from the 24 supplied records. Validation checks cover normal input, empty input and a synthetic invalid-severity case.

## Key observations
- 24 records and 6 fields are present.
- Severity counts: 10 high, 4 medium and 10 low.
- Event-type counts: 11 configuration_change, 8 access_denied and 5 login.
- Two high-severity records have decision `allow` (EVENT-0004 and EVENT-0022). These are review candidates only; the supplied dictionary does not explain what `allow` means.
- Six high-severity records have decision `review`; review ownership, age and SLA are not supplied.

## Important assumptions and limitations
1. The data is fictional practice data, as stated in the supplied task documents.
2. The data dictionary gives field meanings at a high level but does not define allowed values, decision semantics, severity thresholds or an authorization policy matrix.
3. Therefore, no record is labelled a confirmed vulnerability solely from its severity/decision combination.
4. The values `low`, `medium`, `high` are the observed severity values; the invalid-value test uses synthetic `urgent` only to demonstrate a constraint check. Confirm the authoritative allowed-value list with the lab owner.
5. Validation results document repeatable project QA/simulations. They do not claim that Microsoft Excel was executed on the user's device.
6. No real accounts, production systems, credentials or personal records were accessed.

## Reproduction
1. Open `Security_Analysis_Task03.xlsx` in Microsoft Excel, LibreOffice Calc or upload it to Google Sheets.
2. Review the `Raw Data`, `Data Dictionary`, `Summary`, `Defensive Findings` and `Validation` sheets.
3. Compare the findings with `input/practice-data.csv`.
4. Read each validation evidence note in `evidence/`.

## Validation summary
See `validation/validation-results.csv`. T01 checks the normal supplied input; T02 simulates an empty input; T03 uses a clearly labelled synthetic invalid severity value. Each evidence file records the method and observed result.

## Safety and scope
Use only the supplied synthetic data and authorized local/sandbox environments. Do not use these findings to make claims about a real organization or production environment.
