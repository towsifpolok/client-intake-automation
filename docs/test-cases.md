# Test Cases

Tested on 2026-12-07 with fake names and my own GMU inbox. Screenshots are in the `screenshots/` folder and in *Client Intake Automation - Test Screenshots.docx*.

| # | Scenario | Input | Expected | Actual | Result |
|---|---|---|---|---|---|
| 1 | Normal request | Urgent: No, consent given | Row logged with Status New; standard email to advisor; confirmation to client | Row REQ-20261207-063143 logged; standard alert and client confirmation received (`08b`, `08d`) | Pass |
| 2 | Urgent request | Urgent: Yes | Row logged; High-importance email with full details; confirmation sent | Rows REQ-20261207-061705 and -062826 logged; High-importance alert with every answer and the RequestID (`08`) | Pass |
| 3 | Phone preference | Preferred contact: Phone | Confirmation says the advisor will contact by Phone | Not run yet. All test submissions used Email | Not run |
| 4 | Optional field blank | Phone left empty | Flow succeeds; Phone cell empty | Row REQ-20261207-061705 logged with an empty Phone cell (`07`) | Pass |
| 5 | No consent | Consent: I do not agree | Operator alerted; flow stops before logging; run shows Canceled | Operator alert received, no row logged, run Canceled (`08c`, `09`) | Pass |
| 6 | Forced failure | Temporary **Compose** with `div(1, 0)` at the start of Try, then submit | Try fails; Catch sends failure email with run link and manual fallback | Compose failed (divide by zero); later Try steps skipped; Catch sent the alert linking to the failed run (`11a`, `11b`, `11c`). Compose deleted afterward | Pass |
| 7 | Digest with open items | 2 rows New, 1 row Done | Email lists only the New rows in a table | Email listed the 2 New rows; the Done row was left out; dates shown as `yyyy-MM-dd HH:mm` (`05`, `06`) | Pass |
| 8 | Digest with nothing open | All rows Done | No email sent | Condition took the False branch; no email | Pass |
| 9 | Unique IDs | Several submissions minutes apart | Different RequestIDs | REQ-20261207-061705, -062826, -063143 | Pass |

To test the digest without waiting for 8 AM, open the flow and click **Test > Manually**.

## Issues found and fixed during testing

| Issue | Cause | Fix |
|---|---|---|
| Digest still emailed after rows were set to Done | The Excel connector reads the saved copy of the workbook, and edits take about a minute to sync | Wait about a minute after editing IntakeLog before running a test |
| SubmittedAt showed as `46363.05` in the digest | Excel stores dates as serial numbers, and List rows returns them raw by default | Set List rows **DateTime Format** to ISO 8601 and format the column with `formatDateTime(item()?['SubmittedAt'], 'yyyy-MM-dd HH:mm')` |
| A caught failure showed as **Succeeded** in run history | The run status comes from the last step, which was the alert email | Added a **Terminate (Failed)** step at the end of Catch so real failures show red |

## Note on consent

The consent question offers "I agree" and "I do not agree", so the no-consent branch can be tested straight from the form (test 5). The flow alerts the operator and stops with Terminate (Cancelled) before anything is logged.
