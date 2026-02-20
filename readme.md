📌 Job Application Tracking System (Salesforce CRM Project)
📖 Project Overview

The Job Application Tracking System is a Salesforce-based HR management solution designed to streamline the recruitment process.

This system centralizes candidate data, manages job positions, enforces validation rules, and automates email communication when a candidate is selected.

The goal of this project is to demonstrate Salesforce data modeling, automation, and business process implementation using declarative tools.

🎯 Problem Statement

Organizations often track recruitment manually using spreadsheets or emails, which leads to:

Poor visibility of candidate status

Manual follow-ups

Data inconsistency

No automation

This project solves these issues by automating and structuring the recruitment workflow in Salesforce.

🏗️ System Architecture
🔹 Custom Objects

Job Position

Position Title (Record Name)

Department (Picklist: IT, HR, Marketing, Sales)

Location (Text)

Status (Open / Closed)

Candidate

Candidate Name (Record Name)

Email

Phone

Experience (Years)

Application Date

Interview Date

Application Status (Applied, Screening, Interview Scheduled, Selected, Rejected)

Lookup Relationship → Job Position

🔗 Relationships

One Job Position can have multiple Candidates

Implemented using Lookup Relationship

⚙️ Business Logic Implementation
✅ Validation Rule

Ensures interview date is not earlier than application date.

Interview_Date__c < Application_Date__c

Prevents invalid data entry.

✅ Record-Triggered Flow Automation

When:

Application Status = Selected

The system automatically:

Sends a congratulatory email to the candidate.

This removes manual HR communication effort and ensures consistency.

🛠️ Salesforce Features Used

Custom Objects

Custom Fields & Picklists

Lookup Relationships

Validation Rules

Record-Triggered Flows

Email Automation

Flow Debugging

Flow Version Control

🚀 How to Test the Project

Create a Job Position record.

Create a Candidate record linked to the Job Position.

Ensure Email field is filled.

Change Application Status to “Selected”.

Save the record.

Email should be triggered automatically.

📊 Potential Enhancements

Approval Process for candidate selection

Dashboards & Reports for recruitment analytics

Interview reminder automation

Integration with external HR systems

Role-based access control

🎓 Learning Outcomes

Through this project, I gained practical experience in:

Salesforce data modeling

Automation using Flow Builder

Business rule implementation

Debugging and version control

Real-world HR workflow simulation

👨‍💻 Author

Bunni Sannapu
Salesforce Developer 