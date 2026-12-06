# Autonomous Procurement Workflow

An AI-powered procurement automation project built using **n8n and Google Gemini**.

## About the Project

Traditional procurement involves several manual activities, such as employee verification, purchase request processing, manager approvals, vendor selection, and purchase order generation.

This project aims to automate the complete procurement process, from employee request submission to purchase order generation, reducing repetitive manual work while keeping humans involved in important decisions.

## How It Works

1. **Request Submission:** Employees submit purchase requests through Google Forms, providing their details and purchase requirements.

2. **Employee Verification:** The workflow checks the employee ID, name, and employment status against the Employee Database in Google Sheets.

3. **AI-Based Request Processing:** An AI Agent powered by **Google Gemini** analyzes the purchase request, extracts important details, identifies missing information, and flags requests that require human judgment.

4. **Approval Decision:** The system applies predefined rules to determine whether a request can be automatically approved or requires manager approval. Routine requests up to ₹10,000 may be auto-approved if they meet the configured conditions.

5. **Manager Approval:** Requests requiring human judgment are sent to the department head. The manager can approve or reject the request through Google Sheets.

6. **Purchase Order Generation:** Once approved, the workflow compares available mock vendors, selects a suitable vendor, generates a purchase order PDF, updates Google Sheets, and sends email notifications.

## Tech Stack

- **n8n** – Workflow Automation and Orchestration
- **Google Gemini** – AI-Based Request Processing
- **Google Forms** – Purchase Request Submission
- **Google Sheets** – Employee Records and Request Management
- **Gmail** – Email Notifications
- **JavaScript** – Validation, Decision-Making, and Vendor Comparison

## Key Features

- Automated employee verification
- AI-based purchase request analysis
- Structured extraction of request information
- Rule-based automatic approval
- Human-in-the-loop manager approval
- Automated vendor comparison
- Purchase order number and PDF generation
- Automated email notifications
- Google Sheets record updates

## Workflow File

The exported n8n workflow is included in this repository:

`B1: Autonomous Procurement (Sheet Manual Approval).json`

Import the JSON file into n8n to explore and configure the workflow.

## Project Outcome

The project demonstrates how an entire procurement process can be automated instead of automating individual tasks.

It combines AI-based understanding, rule-based decisions, and human approval to reduce manual coordination and connect the procurement process from beginning to end.

## Note

This is a prototype project using mock vendor data. It generates purchase orders and notifications but does not perform actual purchases or payments.
