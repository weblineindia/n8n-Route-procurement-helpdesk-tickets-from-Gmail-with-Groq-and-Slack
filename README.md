# Procurement Email Classification & Ticket Routing Workflow

## Quick Overview

This workflow monitors a Gmail inbox for incoming procurement requests, uses Groq (Llama 3.1) to classify and prioritize each request, applies SLA-based routing logic, escalates high-risk requests to Slack, creates tickets in an external ticketing system, sends automated acknowledgement emails, and logs every interaction to Google Sheets for tracking and reporting.

---

# How It Works

1. Monitors a Gmail inbox every minute for new procurement request emails.
2. Extracts key email details including sender, subject, body, timestamps, Gmail thread ID, message ID, and generates a unique procurement ticket ID.
3. Checks Google Sheets to determine whether the email thread has already been processed, preventing duplicate ticket creation.
4. Sends the email content to Groq (Llama 3.1), which classifies the request by category, urgency, sentiment, risk level, and responsible team. The workflow then applies SLA rules to determine deadlines, routing queues, and escalation requirements.
5. If the request requires escalation, posts a detailed alert to Slack and creates a high-priority ticket through an HTTP API. Otherwise, it creates a standard ticket using the configured ticketing system.
6. Uses Groq to generate an internal status summary, sends an acknowledgement email to the requester via Gmail, and records the complete ticket information, AI analysis, routing decisions, and SLA details in Google Sheets.

---

# Setup

1. Configure your **n8n instance** (self-hosted or cloud).
2. Connect Gmail OAuth2 credentials for both the Gmail Trigger and automated email replies.
3. Add Groq API credentials and verify that the selected Llama 3.1 model is available.
4. Configure Google Sheets OAuth2 credentials and update the spreadsheet and worksheet used for duplicate detection and ticket logging.
5. Connect Slack OAuth2 credentials and select the channel for procurement escalation notifications.
6. Replace the sample HTTP request URLs with your production ticketing platform APIs (such as Jira, ServiceNow, Freshdesk, or Zendesk).
7. Verify that your Google Sheets document includes the required columns, including:
   - Thread ID
   - Ticket ID
   - Category
   - Urgency
   - Risk Level
   - Assigned Team
   - SLA Deadline
   - Ticket Status

---

# Requirements

- **n8n instance** (Self-hosted or Cloud)
- Gmail OAuth2 credentials
- Groq API credentials
- Google Sheets OAuth2 credentials
- Slack OAuth2 credentials
- Ticketing System API (HTTP)
- Gmail Trigger node

---

# Additional Information

## How to Customize Nodes

### Gmail Trigger

Customize:

- Polling frequency
- Email filters
- Labels
- Multiple inboxes

### AI Classification

Modify the Groq prompt to classify:

- Procurement categories
- Purchase priorities
- Business impact
- Compliance risks
- Vendor requests
- Approval requirements
- Department ownership

### SLA Rules

Adjust routing based on:

- Priority level
- Risk score
- Request category
- Business hours
- Department SLAs
- Escalation policies

### Ticket Creation

Replace the HTTP node with:

- Jira
- ServiceNow
- Freshdesk
- Zendesk
- Linear
- Azure DevOps
- Custom REST APIs

### Slack Notifications

Customize:

- Alert formatting
- Multiple channels
- Team mentions
- Escalation levels

### Google Sheets

Add additional fields such as:

- Resolution status
- Response time
- Assigned owner
- Approval stage
- Procurement value
- Vendor name

---

# Add-ons

Extend the workflow with:

- Microsoft Teams notifications
- SMS alerts
- Procurement approval workflows
- ERP integration (SAP, Oracle, Dynamics)
- Vendor database integration
- Power BI dashboards
- Tableau reporting
- Google Looker Studio dashboards
- Automatic ticket assignment
- Escalation reminders
- SLA breach monitoring
- Executive reporting

---

# Use Case Examples

### Procurement Helpdesk

Automatically classify procurement requests and route them to the appropriate purchasing teams.

### Purchase Approval Management

Prioritize urgent procurement requests and enforce SLA-driven response times.

### Enterprise Procurement Operations

Reduce manual ticket triage while improving response consistency through AI-powered classification.

### Vendor Support

Automatically acknowledge supplier requests and maintain complete communication logs.

### Shared Services Automation

Centralize procurement request management across multiple departments with intelligent routing and escalation.

---

# Troubleshooting Guide

| Issue | Possible Cause | Solution |
|--------|----------------|----------|
| Gmail trigger not detecting emails | Gmail credentials expired or filters misconfigured | Reconnect Gmail and review trigger filters |
| Duplicate tickets created | Thread lookup failed | Verify Google Sheets thread ID mapping |
| AI classification fails | Invalid response from Groq | Review prompts and JSON parsing logic |
| Ticket creation fails | Incorrect HTTP endpoint or authentication | Verify ticketing API URL, headers, and credentials |
| Slack alerts not sent | Invalid Slack OAuth or channel configuration | Reconnect Slack credentials and verify channel permissions |
| Auto-reply email not delivered | Gmail sending permissions | Verify Gmail OAuth configuration and sending limits |
| Google Sheets logging fails | Spreadsheet mapping incorrect | Verify spreadsheet ID, worksheet, and column mappings |
| SLA deadlines incorrect | Routing rules misconfigured | Review SLA calculation logic and business rules |
| Workflow executes slowly | High email volume | Process emails in batches and optimize polling frequency |

---

# Need Help?

Want help setting up this workflow, integrating your ticketing platform, customizing AI classification logic, or building enterprise procurement automation?

You can **hire n8n developers** to implement and customize intelligent procurement workflows for real-world business operations.

Our team can assist with:

- End-to-end n8n workflow implementation
- Groq AI integration and prompt optimization
- Gmail and Google Sheets automation
- Slack notification workflows
- Jira, ServiceNow, Freshdesk, and custom ticketing integrations
- Procurement workflow automation
- SLA management and escalation logic
- Enterprise business process automation

Whether you need small customizations or a fully tailored procurement automation platform, our experts can help you accelerate implementation and improve operational efficiency.

👉 **Hire n8n Developers:** https://www.weblineglobal.com/hire/n8n-developers/

👉 **Contact WeblineIndia:** https://www.weblineindia.com/contact-us.html
