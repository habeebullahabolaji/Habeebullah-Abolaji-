METEUR GROUP — Recruitment Automation Assistant

Project Overview

An AI-powered recruitment workflow built with n8n to streamline candidate application processing, assess candidate suitability, organise recruitment records, and support recruitment-team communication.

Business Problem

Recruitment teams often spend significant time reviewing applications, organising candidate information, tracking application stages, and preparing follow-ups.

This project demonstrates how workflow automation and AI can support these activities through a structured recruitment process.

Workflow Architecture

1. Application Intake: Receives candidate information through an n8n webhook.
2. Data Processing: Organises candidate details, including name, email, role, experience, and technical skills.
3. AI Assessment: Evaluates candidate information and generates a suitability score with an assessment category.
4. Candidate Records: Stores and manages application information in Google Sheets.
5. Recruitment Tracking: Tracks application stages and follow-up status.
6. Team Notifications: Sends recruitment updates through Slack.
7. Follow-up Preparation: Supports the preparation of candidate communications.

Technical Stack

- n8n — Workflow orchestration
- Webhooks — Application intake
- AI Agents — Candidate assessment
- Google Sheets — Candidate database
- Slack — Recruitment notifications
- JSON — Structured data processing
- HTTP and API integrations — Workflow connectivity

Example Assessment

Field| Example
Candidate| John Doe
Position| Frontend Developer
Experience| 3 years
Skills| React, JavaScript
AI Fit Score| 68
Assessment| Moderate Fit
Application Stage| Applied

The workflow uses a configurable suitability threshold to support recruitment decisions. AI assessments are intended to assist human reviewers, not replace final hiring decisions.

Key Capabilities Demonstrated

- Webhook-based application intake
- AI-assisted candidate evaluation
- Structured candidate data processing
- Google Sheets integration
- Recruitment-stage tracking
- Automated Slack notifications
- Follow-up preparation
- Workflow troubleshooting and data matching

Reliability Considerations

The workflow was tested with sample candidate information. During development, candidate ID matching and spreadsheet data consistency required troubleshooting, including whitespace-related lookup issues.

These checks helped improve the reliability of candidate record retrieval and tracking.

Project Positioning

An independent portfolio project developed under:

METEUR GROUP

Driving Progress. Creating Impact.

Developed by Habeebullah Abolaji
Senior AI Automation Specialist | AI Agents & Workflow Engineering
