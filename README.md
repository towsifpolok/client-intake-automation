# Client Intake Automation (Power Automate)

A low-code workflow that replaces manual intake of client meeting requests. A client submits a Microsoft Form, and Power Automate logs it, routes it by urgency, confirms with the client, and emails a weekday digest of open requests. If something fails, the operator gets an email with a link to the failed run.

Built with **Microsoft Power Automate, Forms, Excel Online, and Outlook**. All data is synthetic.

## The Problem

Without automation, someone has to check an inbox, copy each request into a spreadsheet, decide whether it is urgent, forward it to an advisor, and reply to the client. That means entering the same data twice, slow responses to urgent requests, and requests that are easy to miss.

## Before and After

| Step | Before (manual) | After (automated) |
|---|---|---|
| Record the request | Copy from email into a spreadsheet | Logged to Excel right away with a unique ID |
| Spot urgent requests | Depends on someone reading in time | Urgent requests get a High-importance alert |
| Confirm with the client | Manual reply | Automatic confirmation with a reference number |
| Track open requests | Scan the spreadsheet | Weekday 8 AM digest of everything still open |
| Notice failures | Often not noticed | Error email with the run link and fallback steps; the run is marked Failed |

## How It Works

```mermaid
flowchart TD
    A[Client submits Microsoft Form] --> B[Get response details]
    B --> C[Create Request ID]
    C --> T
    subgraph T [Try]
        D{Consent given?} -- no --> D1[Alert operator, stop as Cancelled]
        D -- yes --> E[Add row to Excel IntakeLog]
        E --> F{Urgent?}
        F -- yes --> G[High-importance email to advisor]
        F -- no --> H[Standard email to advisor]
        G --> I[Confirmation email to client]
        H --> I
    end
    T -- failed or timed out --> X[Catch: email operator with run link<br/>and manual fallback, then mark run Failed]

    S[Weekdays 8 AM] --> L[List rows where Status = New]
    L --> M{Any rows?}
    M -- yes --> N[HTML table digest email]
    M -- no --> O[No email sent]
```

### Flow 1: Intake Router
Runs on each form submission. The main steps sit inside a **Try** scope. A **Catch** scope runs only if Try fails or times out. It emails the operator a direct link to the failed run, then ends the run as **Failed** so it shows up in run history.

### Flow 2: Daily Intake Digest
Runs weekdays at 8 AM Eastern. It pulls rows with `Status = New` and emails them as a table. If the list is empty, it sends nothing.

## Data Mapping

| Form question | Excel column | Used for |
|---|---|---|
| *(generated)* | RequestID | `REQ-yyyyMMdd-HHmmss`, shown to the client and the advisor |
| *(generated)* | SubmittedAt | Eastern time, `yyyy-MM-dd HH:mm` |
| Full name | Name | Emails, digest |
| Email | Email | Client confirmation |
| Phone (optional) | Phone | Urgent alert |
| Preferred contact method | PreferredContact | Confirmation wording, advisor emails |
| Meeting Type | MeetingType | Advisor emails, digest |
| What would you like to discuss? (optional) | Topics | Urgent alert |
| Is this urgent? | Urgent | Routing, digest |
| Consent (I agree / I do not agree) | *(not stored)* | Gate: the flow stops without it |
| *(set by flow)* | Status | `New` on creation; staff change it to `Done` |
| *(staff use)* | Notes | Free text |

## Error Handling and Manual Fallback

| Failure | What happens |
|---|---|
| Excel file renamed, moved, or locked | Catch emails the operator with the run link, and the run is marked Failed |
| Email action fails | Same as above |
| No consent | Operator alerted, flow stops as Cancelled, nothing logged, no client email |
| No open requests | Digest sends nothing |

**Manual fallback:** if the flow is off or failing, staff open the responses in Microsoft Forms and add each one to IntakeLog by hand. Every failure email includes these steps.

## Testing

I ran 9 test cases, and 8 passed. The one not run yet is the Phone contact preference. The tests cover:
- standard and urgent routing
- a blank optional field
- declined consent
- a forced failure
- the digest, both with open requests and with nothing open
- unique IDs

Testing turned up three issues, all fixed:
- the Excel sync delay
- dates showing as serial numbers
- caught failures showing as Succeeded

See [docs/test-cases.md](docs/test-cases.md).

## Screenshots

| | |
|---|---|
| Excel log after tests | ![Log](screenshots/07-excel-log-after-tests.png) |
| Urgent alert | ![Urgent](screenshots/08-urgent-email.png) |
| Client confirmation | ![Confirmation](screenshots/08d-client-confirmation.png) |
| Run history | ![Runs](screenshots/09-run-history.png) |
| Forced failure caught | ![Failure](screenshots/11a-forced-failure-try.jpg) |
| Failure alert email | ![Failure email](screenshots/11c-flow-failed-email.jpg) |
| Daily digest email | ![Digest](screenshots/06-digest-email.jpg) |

All screenshots are in [`screenshots/`](screenshots).

## Rebuild It

Follow [docs/build-guide.md](docs/build-guide.md), or import the packages in [`flow-export/`](flow-export) (Power Automate > My flows > Import). You'll be asked to sign in to your own Forms, Excel, and Outlook connections.

## Limitations

- Phone is optional on the form. Forms can't require it only when the client picks Phone as their contact method.
- The Excel connector reads the saved copy of the workbook, so edits can take about a minute to show up in a flow run.
- Excel isn't built for several people editing at once. A SharePoint list would hold up better.

## What I Would Add Next

- Store the log in a SharePoint list instead of Excel
- Post urgent alerts to a Teams channel
- Let advisors mark a request `Done` from an approval button in their email
