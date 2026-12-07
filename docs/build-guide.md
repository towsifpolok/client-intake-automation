# Build Guide

Step-by-step instructions to rebuild both flows as I built them. Estimated time: 2 to 3 hours.

**What you need:** a Microsoft 365 account with Forms, Excel, Outlook, and Power Automate. I used my GMU account. Go to https://make.powerautomate.com and sign in to check you have access.

Use **synthetic data only**, and send test emails to your own address.

Screenshot file names below match the files in [`screenshots/`](../screenshots).

---

## Part 1: Set Up the Form and Log

### 1.1 Create the form
Go to https://forms.office.com and create a form called **Client Meeting Request (Demo)**.

| # | Question | Type | Required |
|---|---|---|---|
| 1 | Full name | Text | Yes |
| 2 | Email | Text | Yes |
| 3 | Phone | Text (subtitle: "Required if you prefer phone calls") | No |
| 4 | Preferred contact method | Choice: Email, Phone | Yes |
| 5 | Meeting Type | Choice: Annual review, New goal, Withdrawal request, Other | Yes |
| 6 | What would you like to discuss? | Text (long answer) | No |
| 7 | Is this urgent? | Choice: Yes, No | Yes |
| 8 | I agree to be contacted about this request | Choice: I agree, I do not agree | Yes |

Phone is optional because Forms can't make a question required only when another answer is "Phone". See Limitations in the README.

### 1.2 Create the log
1. In OneDrive, create a folder named **Intake Automation**. Inside it, create an Excel workbook named **IntakeLog.xlsx**.
2. In row 1, type these headers: `RequestID`, `SubmittedAt`, `Name`, `Email`, `Phone`, `PreferredContact`, `MeetingType`, `Topics`, `Urgent`, `Status`, `Notes`
3. Select A1:K1, then **Insert > Table**, and check "My table has headers".
4. Rename the table **IntakeLog**. On a narrow screen the Table Name box may be hidden. If so, use **Formulas > Name Manager**.

---

## Part 2: Flow 1, Intake Router

Go to Power Automate > **Create > Automated cloud flow**. Name: **Intake Router**. Trigger: **When a new response is submitted** (Microsoft Forms). Select your form.

### 2.1 Get the answers
Add **Get response details** (Forms). Form: your form. Response Id: `Response Id` from the trigger.

### 2.2 Create a Request ID
Add **Initialize variable**:
- Name: `RequestID`
- Type: String
- Value (expression): `concat('REQ-', formatDateTime(utcNow(), 'yyyyMMdd-HHmmss'))`

### 2.3 Wrap the main steps in a Try scope
Add a **Scope** and rename it **Try**. Steps 2.4 to 2.7 go inside it.

### 2.4 Check consent
Inside Try, add a **Condition** named **Consent given**: the answer to question 8 `is equal to` `I agree`.

- **True:** leave it empty. The flow continues below the condition.
- **False:**
  - Add **Send an email (V2)** named **Alert operator - no consent**, sent to yourself.
    - Subject: `Intake blocked: no consent - ` + `RequestID`
    - Body: "A meeting request was submitted without consent to be contacted. It was not logged and no email was sent to the client. No action needed unless the form settings changed."
  - Then add **Terminate** with Status **Cancelled**.

### 2.5 Log the request
Add **Add a row into a table** (Excel Online (Business)), named **Log request to Excel**. Location: OneDrive for Business. File: `/Intake Automation/IntakeLog.xlsx`. Table: IntakeLog.

| Column | Value |
|---|---|
| RequestID | `RequestID` variable |
| SubmittedAt | Expression: `convertFromUtc(utcNow(), 'Eastern Standard Time', 'yyyy-MM-dd HH:mm')` |
| Name, Email, Phone, PreferredContact, MeetingType, Topics, Urgent | Matching answers from Get response details |
| Status | `New` |

### 2.6 Route by urgency
Add a **Condition** named **Is urgent**: the answer to "Is this urgent?" `is equal to` `Yes`.

- **True:** add **Send an email (V2)** named **Urgent alert to advisor**, sent to the advisor (your address). Importance: **High**.
  - Subject: `[URGENT] Meeting request ` + `RequestID`
  - Body: `Urgent meeting request - respond the same business day. Name: … | Email: … | Phone: … | Contact by: … | Meeting type: … | Topics: … | Request ID: …`, filled in with the form answers.
- **False:** add **Send an email (V2)** named **Standard alert to advisor**. Importance: Normal.
  - Subject: `New meeting request ` + `RequestID`
  - Body: `New meeting request - respond within one business day. Name: … | Contact by: … | Meeting type: … | Request ID: …. Full details are in IntakeLog.`

You can't copy actions in the new designer, so build the two emails separately. The standard one is kept short on purpose because the full details are in the log.

### 2.7 Confirm with the client
Add **Send an email (V2)** named **Confirm with client**, sent to the form's `Email` answer.
- Subject: `We received your meeting request - reference ` + `RequestID`
- Body: `Hi [Name], thank you for your meeting request. An advisor will contact you by [PreferredContact]. Your reference number is [RequestID]. This is a demo project with synthetic data.`

### 2.8 Add a Catch scope for errors
1. Below Try (not inside it), add another **Scope** and rename it **Catch**.
2. On Catch, open **Settings > Run after**. Uncheck "is successful", then check **has failed** and **has timed out**.
3. Inside Catch, add **Send an email (V2)** named **Alert operator - flow failed**, sent to yourself.
   - Subject: `Intake Router failed - ` + `RequestID`
   - Body: "The Intake Router flow failed or timed out. Open the failed run:", followed by this expression, which builds a link to the run:
     ```
     concat('https://make.powerautomate.com/environments/', workflow()?['tags']?['environmentName'], '/flows/', workflow()?['name'], '/runs/', workflow()?['run']?['name'])
     ```
     Then: "Manual fallback: open the responses in Microsoft Forms and add this request to IntakeLog by hand."
4. After the email, add **Terminate** named **Mark run as failed**. Status: **Failed**. Code: `IntakeRouterFailed`. Message: `Try scope failed; operator alerted by email.`

Why step 4 matters: Power Automate sets a run's status from its last step. Without the Terminate, a caught failure ends with a successful email and shows as **Succeeded** in run history, which hides the problem.

📸 `09a-flow-details.png`, `09-run-history.png`

---

## Part 3: Flow 2, Daily Intake Digest

Go to **Create > Scheduled cloud flow**. Name: **Daily Intake Digest**. Set Recurrence to repeat weekly at 8:00 AM, Time zone Eastern, on Monday to Friday.

1. **List rows present in a table**: IntakeLog. Under Advanced parameters:
   - **Filter Query**: `Status eq 'New'`
   - **DateTime Format**: `ISO 8601`. Without this, Excel returns dates as serial numbers such as `46363.05`.
2. **Condition** named **Any open requests**: expression `length(outputs('List_rows_present_in_a_table')?['body/value'])` `is greater than` `0`.
   - **False:** leave it empty. This stops a blank email from going out.
   - **True:** continue with steps 3 and 4.
3. **Create HTML table**: From = `body/value` from List rows. Columns: **Custom**.

   | Header | Value |
   |---|---|
   | Request | `RequestID` |
   | Name | `Name` |
   | Type | `MeetingType` |
   | Urgent | `Urgent` |
   | Submitted | Expression: `formatDateTime(item()?['SubmittedAt'], 'yyyy-MM-dd HH:mm')` |

4. **Send an email (V2)** named **Send digest email**, sent to yourself.
   - Subject: `Open intake requests: ` + the length expression from step 2
   - Body: "Requests still marked New in IntakeLog:" + the HTML table output

📸 `05-daily-digest-run.jpg`, `06-digest-email.jpg`

---

## Part 4: Test It

Run every case in [test-cases.md](test-cases.md) and record the results. Use fake names and your own email.

Two testing tips:
- **Wait about a minute after editing IntakeLog before running the digest.** The Excel connector reads the saved copy of the workbook, so edits made seconds before a run can be missed.
- **To test Catch,** add a temporary **Compose** step at the start of Try with the expression `div(1, 0)`, submit a form, and then delete the Compose step.

📸 `07-excel-log-after-tests.png`, `08-urgent-email.png`, `08b-standard-email.png`, `08c-no-consent-email.png`, `08d-client-confirmation.png`, `10-forms-responses.png`, `11a-forced-failure-try.jpg`, `11b-catch-ran.jpg`, `11c-flow-failed-email.jpg`

---

## Part 5: Export for GitHub

1. Go to Power Automate > My flows > Intake Router > **Export > Package (.zip)**, and save it to `flow-export/`.
2. Repeat for Daily Intake Digest.
3. Don't export real form responses.

If Export isn't available on your account, the screenshots and this guide are enough to rebuild the flows.
