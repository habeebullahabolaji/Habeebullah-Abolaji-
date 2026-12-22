METEUR GROUP — Weekly Operations & HR Intelligence System

Project Overview

An AI-powered operations and HR reporting system built with n8n. It consolidates business records, analyses operational performance, identifies important exceptions, and prepares structured weekly management reports.

Business Problem

Business managers often receive operational information from different sources, making it difficult to monitor task completion, attendance, leave requests, and outstanding issues in one place.

This project demonstrates how workflow automation and AI can turn scattered operational records into a structured management report.

Workflow Architecture

1. Scheduled Execution: Initiates the weekly reporting workflow.
2. Data Collection: Retrieves task, attendance, and leave-request records from Google Sheets.
3. Data Processing: Validates records, checks for duplicates, and calculates operational summaries.
4. AI Analysis: Uses an AI Agent to interpret the processed information.
5. Structured Reporting: Generates a headline, highlights, risks, recommended actions, and an overall status.
6. Human Approval: Allows the report to be reviewed before distribution.
7. Report Distribution: Sends the approved report through Gmail and operational notifications through Slack.

Technical Stack

- n8n — Workflow orchestration
- Google Sheets — Operational database
- AI Agents — Management report analysis
- Structured Output Parser — Consistent AI response formatting
- Gmail — Report distribution
- Slack — Team notifications
- JSON — Structured data processing

Sample Reporting Results

Reporting period: 14–18 December 2026

Metric| Result
Total tasks| 4
Completed tasks| 2
Overdue tasks| 2
Attendance records| 25
Present| 17
Absent| 3
Late| 5
Leave requests| 5
Approved leave| 2
Pending leave| 3
Overall report status| At risk

The workflow's data-quality audit also identified duplicate records during testing, including 125 duplicate attendance rows and 745 duplicate leave rows.

Key Capabilities Demonstrated

- Multi-source Google Sheets integration
- Automated weekly reporting
- Data validation and duplicate detection
- Operational performance calculations
- AI-powered analysis and recommendations
- Structured AI output
- Human-in-the-loop approval
- Gmail and Slack integration

Reliability and Human Oversight

The workflow includes data-quality checks and a human approval stage before the report is distributed. AI-generated findings are therefore reviewable before they reach management.

Project Positioning

An independent portfolio project developed under:

METEUR GROUP

Driving Progress. Creating Impact.

Developed by Habeebullah Abolaji

Senior AI Automation Specialist | AI Agents & Workflow Engineering
