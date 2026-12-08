# Automated Personalized Email Outreach (n8n + Excel)

An automated n8n workflow that accepts an uploaded `.xlsx` spreadsheet via a web form, parses contact details from the `Contacts` sheet, and sends personalized HTML webinar invitation emails to every recipient using SMTP—with built-in fault tolerance so individual row failures do not halt the batch.

## Architecture Flow

```mermaid
flowchart LR
    A[On Form Submission<br/>.xlsx Upload] --> B[Extract from File<br/>Sheet: Contacts]
    B --> C[Send an Email<br/>Personalized HTML via SMTP]
    C -->|On Error: Continue| D[Batch Complete<br/>Individual Failures Isolated]
```

## Workflow Overview

1. **Form Trigger (`On form submission`):** Exposes an n8n upload form restricted to `.xlsx` files.
2. **Spreadsheet Extraction (`Extract from File`):** Reads binary `.xlsx` data specifically from the `Contacts` sheet and maps Row 1 headers (`Name`, `Company`, `Position`, `Email`) to structured JSON items.
3. **Personalized SMTP Delivery (`Send an Email`):** Iterates across all contact rows dynamically, injects `{{ $json.Name }}`, `{{ $json.Position }}`, and `{{ $json.Company }}` into the subject and HTML body, and runs with **On Error: Continue** enabled.

## Input Spreadsheet Format

The uploaded `.xlsx` workbook must contain a sheet named `Contacts` with the following headers in Row 1:

| Column | Description | Example |
| :--- | :--- | :--- |
| `Name` | Full name of the recipient | Aarav Sharma |
| `Company` | Organization name | Nimbus Analytics |
| `Position` | Job title | Data Analyst |
| `Email` | Recipient email address | aarav.sharma@example.com |

## Screenshots

### 1. Workflow Canvas
![Workflow Canvas](n8n_workflow_screen1.png)

### 2. Successful Execution Run
![Successful Execution](n8n_workflow_screen2.png)

### 3. Delivered Personalized Email
![Received Email](n8n_workflow_screen3.png)

## How to Import and Run

1. Open your n8n instance and create a new workflow.
2. Click the **three-dots menu (`...`)** in the top-right corner → **Import from File**, and select `Automated Personalized Webinar Email Outreach (Excel Upload).json`.
3. Open the **Send an Email** node, attach your own **SMTP** credential (e.g., Gmail SMTP on port `465` with an App Password), and update the **From Email** field.
4. Click **Publish** (or **Activate**), open the Form Trigger's **Production URL**, upload your `.xlsx` file, and submit.
