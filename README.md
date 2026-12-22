# Job Application Tracker (n8n)

An n8n workflow that takes a hiring process from "applications sit in an inbox for days" to fully automatic: every applicant gets an instant confirmation, HR is alerted the moment someone applies, candidates are sorted by years of experience, and every applicant receives a decision email and a status update in the sheet without anyone lifting a finger.

Built as the capstone assignment for the TS Academy AI Automation Engineering Bootcamp (2026).

**Demo video:** [Watch the walkthrough and live test on Loom](LOOM_LINK_HERE)

![Workflow canvas](docs/workflow-canvas.png)

## The problem

The client brief came from a small business owner hiring for several roles:

- Applicants heard nothing after applying, and good candidates were lost to faster employers.
- HR only discovered new applications when someone remembered to open the inbox.
- Applications were not stored anywhere readable, and there was no sorting by experience.
- The owner was the bottleneck for sending interview invitations.

Goal: handle the whole intake process automatically, with no manual data entry and no candidate falling through the cracks.

## What the workflow does

| Step | What happens | n8n node |
| --- | --- | --- |
| 1 | The workflow checks the Google Sheet linked to the application form every minute and starts when a new row is added. | `Google Sheets Trigger` (`rowAdded`, polling every minute) |
| 2 | Rows with an empty Full Name are dropped so only real applications continue. | `FilterSheet` (Filter) |
| 3 | The applicant gets a confirmation email addressed by name and position. | `ConfirmationMessage` (Gmail) |
| 4 | HR gets an email with the applicant's name, email, position, years of experience and portfolio link. | `HRnotification` (Gmail) |
| 5 | Name, email, position and experience are mapped into clean fields, with experience converted to a number. | `Edit Fields` (Set) |
| 6 | Applicants are categorised by years of experience: 3 or more is qualified. | `CategorizeApplicants` (If) |
| 7a | **Qualified:** wait, then send an interview invitation. | `Wait` → `InviteForInterview` (Gmail) |
| 7b | **Not qualified:** wait, then send a polite "not progressing at this time" email that encourages them to watch for future roles. | `Wait1` → `BenchNotification` (Gmail) |
| 8 | The applicant's `status` cell in the sheet is updated to `shortlisted` or `Benched`, matched by email address. | `UpdateSheet` / `UpdateSheet1` (Google Sheets, update row) |

```mermaid
flowchart LR
    A[Application form] --> B[(Google Sheet)]
    B --> C[Sheets Trigger<br/>rowAdded, every minute]
    C --> D[Filter<br/>name not empty]
    D --> E[Confirmation email<br/>to applicant]
    E --> F[Notification email<br/>to HR]
    F --> G[Edit Fields]
    G --> H{Experience >= 3 years?}
    H -- Yes --> I[Wait] --> J[Interview invitation] --> K[Sheet status: shortlisted]
    H -- No --> L[Wait] --> M[Application update email] --> N[Sheet status: Benched]
```

## Categorisation logic

| Years of experience | Outcome | Email sent | Sheet status |
| --- | --- | --- | --- |
| 3 or more | Shortlisted | Interview invitation (details to follow) | `shortlisted` |
| Under 3 | Benched | Application update: not progressing at this time | `Benched` |

**Why this threshold:** [ADD YOUR REASONING, for example: three years separates entry-level applicants from people who can work independently in the role.]

The experience value is converted to a number in `Edit Fields` and compared with strict number typing, so the branch does not break on text input. The form field should be a number or dropdown, never free text.

## Application form and sheet

The form collects the data HR needs to decide, and each response lands as a row in Google Sheets:

| Column | Description |
| --- | --- |
| Timestamp | Added automatically by Google Forms |
| Full Name | Applicant name |
| Email | Used for all automated emails and to find the row to update |
| Phone number | Contact number |
| Position | Single-choice question so answers stay clean (Creative Director, Fashion Designer, Content Creator in the demo) |
| Years of Experience | Number field that drives the branching |
| Link to Portfolio | CV or portfolio link |
| status | Written back by the workflow: `shortlisted` or `Benched` |

Note: the Position column header in the sheet has a trailing space (`Position `), and the workflow references it that way. If you recreate the sheet, either keep the space or update the expressions.

## Tech stack

- **n8n Cloud** for orchestration
- **Google Forms** and **Google Sheets** for intake and the applicant database
- **Gmail** (OAuth) for all outgoing email
- Nodes used: Google Sheets Trigger, Filter, Gmail, Edit Fields (Set), If, Wait, Google Sheets (update)

## Results

Live test shown in the demo video:

- A test applicant submitted the form and the row appeared in the sheet automatically.
- The HR notification email arrived with the applicant's details.
- Applicants with 5 and 7 years of experience were marked `shortlisted`; an applicant with 2 years was marked `Benched`.
- [ADD: time from submission to confirmation email, e.g. under X minutes]
- [ADD: manual steps removed per application, e.g. X]

## Screenshots

Add your own screenshots to the `docs/` folder (remove or blur any real personal data first):

| File | What it shows |
| --- | --- |
| `docs/workflow-canvas.png` | Full n8n workflow (included) |
| `docs/google-form.png` | The application form |
| `docs/google-sheet.png` | Sheet with applicant rows and status column |
| `docs/confirmation-email.png` | Confirmation email as received |
| `docs/interview-invitation.png` | Interview invitation email |
| `docs/hr-notification.png` | HR notification email |

## How to run it yourself

1. Create a Google Form with the fields above and link it to a Google Sheet. Add a `status` column.
2. In n8n, import `workflow/job-application-tracker.json` (**Workflows → Import from file**).
3. The export has placeholders where private values were removed. Add your own **Gmail OAuth2** and **Google Sheets OAuth2** credentials and select them in every Gmail and Google Sheets node.
4. In the Google Sheets Trigger and both update nodes, select your own sheet (the export contains `YOUR_SHEET_ID`).
5. In `HRnotification`, replace `hr@example.com` with your HR address.
6. Edit the email text in the confirmation, invitation and application-update nodes to match your company, and set the Wait duration and unit you want.
7. Publish (activate) the workflow, submit a test application, and check your inbox and sheet.

## Limitations and next steps

- The trigger polls the response sheet every minute rather than reacting to the form directly, so there is a short delay before the first email.
- The shortlisting rule uses experience only. Next step: position-specific thresholds and an AI step that summarises each candidate's portfolio for HR.
- Sheet updates match on email address, so the same person applying twice with one email can collide. A unique application ID would be safer.
- Add error handling (retry and an alert email if a Gmail or Sheets node fails) and a check to avoid emailing the same applicant twice.
- Add a scheduling link to the interview invitation so candidates can book a slot themselves.

## About

Built by **Eunice Deinma-George**, backend developer moving into AI automation and agentic workflows.
[LinkedIn](https://www.linkedin.com/in/eunicedeinma-george)
