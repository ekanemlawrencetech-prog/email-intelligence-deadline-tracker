# Email Intelligence & Deadline Tracker

An AI-powered email automation system built with **n8n, Gmail, OpenAI, Google Sheets, and Telegram**. It extracts actionable tasks and deadlines from incoming emails, stores structured task records, and sends Telegram alerts for urgent tasks.

> **Portfolio project by Lawrence Ekanem**  
> Category: AI Automation Engineering

## Demo video

[Watch or download the Project 01 walkthrough (MP4)](https://github.com/ekanemlawrencetech-prog/email-intelligence-deadline-tracker/blob/main/demo-video/Project01_Email-Intelligence_TikTok_1080x1920.mp4)

> GitHub may download the MP4 instead of playing it inline. The video is also stored in the repository's `demo-video/` folder.

## Project overview

Important tasks and deadlines can be buried in everyday email. This project automates the process of identifying actionable work, extracting deadline and urgency information, recording tasks, and notifying the user when a task needs attention.

## What it does

1. Detects incoming Gmail messages.
2. Retrieves the full email content.
3. Normalizes email data for processing.
4. Uses OpenAI to extract actionable tasks, deadline information, and urgency evidence.
5. Validates and structures extracted task data.
6. Checks previously processed task keys to reduce duplicate processing.
7. Saves task records to Google Sheets.
8. Sends Telegram notifications for tasks classified as urgent.
9. Uses a separate error-monitoring workflow to send Telegram alerts when the main workflow fails.

## Architecture

### Main workflow

```text
Gmail Trigger — New Email
          |
          v
Gmail — Get Full Message
          |
          v
Normalize Email
          |
          v
Extract Tasks from Email (OpenAI)
          |
          v
Normalize Email → Extract Tasks → Validate
          |
          v
Check New Task (n8n Data Table)
          |
          v
Google Sheets — Save Task
          |
          +--------------------> Record Processed Task
          |
          v
Is Urgent?
     /        \
   Yes         No
    |
    v
Telegram — Send a text message
```

### Error-monitoring workflow

```text
Error Trigger
      |
      v
Format Error Alert
      |
      v
Telegram — Send Failure Alert
```

## Video demonstration

Watch the project walkthrough: [Project 01 — Email Intelligence & Deadline Tracker](demo-video/Project01_Email-Intelligence_TikTok_1080x1920.mp4)

The original MP4 is included in the repository under `demo-video/`.

## Evidence

### Successful n8n execution

The execution screenshot shows the main workflow completing successfully, with task items moving through validation, Google Sheets storage, processed-task recording, and the urgent-notification branch.

![Successful n8n execution](17.12.2026_11.30.30_REC.png)

### Google Sheets task tracker

The tracker screenshot shows extracted task summaries, sender details, deadlines, urgency levels, urgency reasons, and links to the original emails.

![Google Sheets task tracker](17.12.2026_11.28.18_REC.png)

## Technology stack

| Technology | Role |
|---|---|
| n8n | Workflow orchestration |
| Gmail | Incoming email trigger and message retrieval |
| OpenAI | Task, deadline, and urgency information extraction |
| Google Sheets | Structured task tracking |
| n8n Data Tables | Processed-task key tracking and duplicate checks |
| Telegram | Urgent-task and workflow-failure notifications |
| JavaScript | Data normalization, validation, and error-alert formatting |

## Task data structure

The Google Sheets tracker contains these fields:

- `Task_Key`
- `Gmail_Message_ID`
- `Sender_Name`
- `Sender_Email`
- `Action_Summary`
- `Deadline`
- `Urgency_Level`
- `Urgency_Reason`
- `Original_Email_URL`
- `Handled`
- `Received_At`
- `Processed_At`

The AI extraction stage also captures evidence fields such as task evidence, deadline evidence, deadline precision, and urgency evidence to support validation.

## Duplicate protection

A task key is generated using the Gmail message ID and normalized task evidence. Before processing, the workflow checks the `processed_email_tasks` Data Table for an existing key. This helps prevent previously processed tasks from being saved and notified repeatedly.

## Error monitoring

A separate workflow named **Email Intelligence — Error Monitor** uses an Error Trigger, a JavaScript formatting step, and Telegram to report workflow failures. Alerts can include the workflow name, failed node, error message, execution ID, timestamp in Lagos time, and execution links when available.

## Testing

The workflow was tested with sample emails containing multiple tasks, deadlines, and explicit urgency instructions.

Verified scenarios included:

- Detecting incoming Gmail messages.
- Retrieving full email content.
- Extracting multiple actionable tasks.
- Identifying and normalizing deadlines.
- Detecting explicit urgency.
- Saving task records to Google Sheets.
- Checking for previously processed tasks.
- Sending Telegram alerts for urgent tasks.
- Sending Telegram alerts from the error-monitoring workflow.

The supplied screenshots document a successful workflow execution and the resulting task tracker. No performance benchmarks or commercial deployment claims are made.

## Setup overview

To reproduce the project, configure:

1. An n8n instance.
2. Gmail credentials and a Gmail Trigger.
3. An OpenAI credential and the extraction prompt/schema.
4. A Google Sheets document with the task-tracker columns listed above.
5. An n8n Data Table named `processed_email_tasks` with the required task-key fields.
6. A Telegram bot and chat destination.
7. A separate error workflow, assigned in the main workflow's error-workflow settings.

**Security:** Do not commit API keys, OAuth tokens, bot tokens, private email content, or credential exports. Configure credentials securely in n8n.

## Future improvements

Potential extensions—not currently claimed as implemented—include:

- Task completion tracking and reminders.
- Calendar integration.
- Deadline escalation rules.
- Additional email-provider support.
- A dashboard for outstanding tasks.

## Project details

- **Project:** Email Intelligence & Deadline Tracker
- **Developer:** Lawrence Ekanem
- **Focus:** AI automation, workflow orchestration, data validation, duplicate protection, and error monitoring
