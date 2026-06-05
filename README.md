# Applicant-Tracking-Sys
AI-Powered ATS Pipeline
An automated, end-to-end applicant tracking and resume-screening system built on n8n. Inbound applications are parsed, scored against role criteria by GPT-4o, and logged to a ranked shortlist — turning a cluttered inbox into a clean, auditable hiring pipeline.
Overview
Manual resume screening is slow, inconsistent, and doesn't scale. This pipeline automates the entire first-pass review: it ingests applications from Gmail, extracts and parses resume content, evaluates each candidate against the role's key criteria using an LLM, and writes a scored, ranked record to Google Sheets. Recruiters still make final decisions — they just start from a shortlist instead of raw inbox chaos.
Architecture
A 14-node n8n workflow orchestrating the full candidate lifecycle:
Gmail Trigger → Attachment Extraction → Resume Parsing → Data Normalization
   → GPT-4o Evaluation → Structured Output Parsing → Score & Tag
   → Google Sheets (log + rank) → Conditional Follow-up → Error Handling
How It Works

Ingestion — A Gmail trigger fires when a new application email arrives.
Extraction — The resume attachment is pulled and its text content extracted.
Parsing & normalization — Raw content is cleaned and structured for consistent downstream processing.
AI evaluation — GPT-4o assesses the candidate against the role's key criteria and returns a structured assessment with a match score and supporting reasoning.
Scoring & logging — Each candidate is written to Google Sheets, ranked, and tagged by fit.
Follow-up — Qualified applicants trigger automated next-step actions.
Resilience — Error handling catches malformed attachments and unreliable model output so the pipeline degrades gracefully instead of breaking.

Tech Stack
ComponentTechnologyOrchestrationn8nLLM evaluationOpenAI GPT-4oEmail ingestionGmail APIData store / shortlistGoogle SheetsResume parsingn8n nodes + text extraction
Key Features

End-to-end automation from application receipt to ranked shortlist
LLM-based candidate scoring with structured, auditable reasoning
Consistent, bias-reducing evaluation against fixed role criteria
Graceful error handling for malformed attachments and inconsistent model output
Human-in-the-loop design — automates screening without removing final judgment

Setup
Prerequisites

n8n instance (self-hosted or cloud)
OpenAI API key with GPT-4o access
Google account with Gmail and Sheets API access
Configured OAuth credentials for Gmail and Google Sheets

Installation

Import the workflow JSON into your n8n instance.
Configure credentials:

Gmail OAuth2
Google Sheets OAuth2
OpenAI API key


Set the target Gmail label/filter for incoming applications.
Point the Google Sheets node to your tracking spreadsheet.
Define the role criteria and scoring rubric in the GPT-4o prompt node.
Activate the workflow.

Configuration
The evaluation logic lives in the GPT-4o prompt node. Adjust the role criteria, scoring scale, and output schema there to adapt the pipeline to different positions. The structured output parser expects a consistent JSON shape — update it if you change the schema.
Results

Cut initial screening time substantially by eliminating manual first-pass review
Produced consistent, repeatable candidate assessments
Created a fully auditable record of every evaluation and its reasoning

License
MIT
