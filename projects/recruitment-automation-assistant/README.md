METEUR GROUP — AI Recruitment Automation Assistant

Project Overview

An AI-powered recruitment workflow developed with n8n to streamline candidate application processing, candidate evaluation, recruitment tracking, and communication.

Business Problem

Recruitment teams often spend significant time reviewing applications, organising candidate information, tracking recruitment stages, and preparing follow-ups.

This project demonstrates how workflow automation and AI can support these activities through a structured recruitment pipeline.

Workflow Architecture

1. Application Intake: Receives candidate applications through an n8n webhook.
2. Data Processing: Extracts and organises candidate details, including contact information, experience, desired role, and skills.
3. AI Candidate Evaluation: Analyses candidate information and generates a suitability score with an assessment.
4. Candidate Tracking: Stores application details and evaluation results in Google Sheets.
5. Recruitment Stage Management: Tracks candidate progress through recruitment stages.
6. Follow-up Preparation: Supports the preparation of candidate follow-up communications.
7. Team Notifications: Sends recruitment updates through Slack.

Technical Stack

- n8n — Workflow automation and orchestration
- Webhooks — Application intake
- AI Models — Candidate evaluation
- Google Sheets — Candidate database and tracking
- Slack — Recruitment notifications
- JSON — Structured data exchange

Key Capabilities Demonstrated

- Webhook-based application intake
- Automated candidate data processing
- AI-assisted candidate evaluation
- Candidate suitability scoring
- Google Sheets integration
- Recruitment stage tracking
- Follow-up preparation
- Slack notifications
- Workflow troubleshooting and data consistency checks

Example Test Case

A sample application was processed for a Frontend Developer position.

- Candidate: John Doe
- Experience: 3 years
- Skills: React and JavaScript
- Suitability score: 68
- Assessment: Moderate Fit
- Application stage: Applied

The workflow was configured with a suitability threshold of 70 for its evaluation process.

Reliability and Data Handling

During development, the workflow was tested and refined to address candidate ID formatting and spreadsheet lookup consistency.

These improvements helped ensure that candidate records could be matched and tracked reliably.

Project Positioning

An independent portfolio project developed under:

METEUR GROUP

Driving Progress. Creating Impact.

Developed by Habeebullah Abolaji

Senior AI Automation Specialist | AI Agents & Workflow Engineering
