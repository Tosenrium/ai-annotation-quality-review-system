# ai-annotation-quality-review-system
A workflow automation system for annotation submission intake, validation, duplicate detection, exception routing and human quality review.
# AI Annotation Quality & Review Management System

**A workflow automation solution for annotation intake, validation, duplicate detection, exception routing and human quality review.**

![Status](https://img.shields.io/badge/Status-Zapier%20Published-success)
![Automation](https://img.shields.io/badge/Platform-Zapier-orange)
![Data](https://img.shields.io/badge/Database-Google%20Sheets-34A853)
![Notifications](https://img.shields.io/badge/Notifications-Gmail-red)

## 1. Project Overview

The AI Annotation Quality & Review Management System is a workflow automation solution designed to streamline annotation submission intake, validation and quality-control management.

The system receives annotation submissions through Google Forms, checks records against predefined validation and duplicate-detection rules, identifies exceptions requiring human attention, records outcomes in Google Sheets and sends email notifications to designated reviewers.

The solution demonstrates how low-code automation can improve operational consistency, traceability and quality management in AI data annotation workflows.

**Scope clarification:** This system supports annotation workflow management and quality control. It does not independently perform image recognition or determine annotation correctness without an established reference standard.

## 2. Business Problem

Annotation projects involve multiple contributors submitting potentially large volumes of labelled data.

Without structured quality-control processes, teams may encounter:

- Missing or incomplete submission metadata.
- Duplicate task submissions.
- Unsupported annotation categories.
- Ambiguous or low-confidence annotations.
- Inconsistent review tracking.
- Delayed reviewer notifications.
- Poor visibility into submission status.

This project addresses these challenges through structured workflow automation and human review.

## 3. Solution Architecture

The workflow follows this sequence:

1. **Submission Intake:** Google Forms captures annotation submissions.
2. **Record Lookup:** Google Sheets checks existing records for duplicate task identifiers.
3. **Workflow Routing:** Zapier Paths separate submissions according to configured conditions.
4. **Validation:** Required metadata and annotation flags are evaluated against predefined rules.
5. **Exception Management:** Duplicate and ambiguous submissions are routed for appropriate handling.
6. **Record Management:** Submission outcomes are recorded in the Google Sheets Annotation Register.
7. **Notifications:** Gmail sends review notifications for submissions requiring attention.

## 4. Technology Stack

| Technology | Purpose |
|---|---|
| Zapier | Workflow orchestration and automation |
| Google Forms | Submission interface |
| Google Sheets | Annotation register and operational records |
| Gmail | Reviewer notifications |
| GitHub | Version control and project documentation |

## 5. Core Workflow Capabilities

### Submission Intake

Captures:
- Task ID
- Annotator ID
- Asset reference
- Annotation category
- Annotation label
- Confidence score
- Ambiguity flag
- Annotation notes

### Duplicate Detection

Checks incoming task identifiers against existing spreadsheet records and routes identified duplicates for appropriate handling.

### Quality-Control Rules

Uses configurable conditions to identify:
- Incomplete submissions.
- Ambiguous annotations.
- Unsupported or unexpected categories.
- Duplicate task identifiers.
- Records requiring human review.

### Human-in-the-Loop Review

Submissions requiring review are flagged for manual inspection. Reviewers determine whether annotations are acceptable based on the applicable task requirements and reference standards.

### Operational Recordkeeping

Google Sheets maintains submission records, validation status, duplicate status, review status and exception information.

### Email Notifications

Gmail provides notifications to designated reviewers when a submission requires attention.

## 6. Workflow Routing

The current Zapier implementation uses three principal paths:

| Path | Purpose |
|---|---|
| Path A | Duplicate submission handling |
| Path B | New submission processing and review notification |
| Path C | Additional conditional submission routing |

Each path applies configured conditions before executing its associated spreadsheet actions.

## 7. Testing and Quality Assurance

The implementation has been tested against the following scenarios:

| Test scenario | Expected behaviour |
|---|---|
| Valid submission | Record processed and logged |
| Missing required information | Submission identified for exception handling |
| Duplicate task ID | Duplicate detected and appropriately routed |
| Ambiguous annotation | Submission flagged for human review |
| Unsupported category | Submission identified for validation review |
| Notification or integration failure | Failure identified and documented |

Detailed actual outcomes and supporting evidence should be maintained in the project test register.

## 8. Data Management

The Google Sheets Annotation Register provides a central record of submissions and their operational status.

Key tracking fields include:

- Task_ID
- Annotator_ID
- Asset_Reference
- Annotation_Category
- Annotation_Label
- Confidence_Score
- Ambiguity_Flag
- Submitted_At
- Duplicate_Status
- Validation_Status
- Review_Status
- Exception_Reason
- Notification_Status

## 9. Implementation Status

**Zapier implementation:** Published and activated.

**Google Forms integration:** Configured.

**Google Sheets integration:** Configured and tested.

**Gmail integration:** Configured and tested.

**Workflow routing:** Configured and tested against sample scenarios.

## 10. Project Objectives

This project demonstrates practical competencies in:

- Business process automation.
- Workflow architecture and orchestration.
- Data validation and exception handling.
- Duplicate detection.
- Human-in-the-loop quality management.
- Google Workspace integrations.
- Operational recordkeeping.
- Workflow testing and documentation.

## 11. Author

**Oluwatoki Oluwatosin**

Data Analytics | AI Automation | Workflow Engineering

GitHub: [Tosenrium](https://github.com/Tosenrium)

LinkedIn: [Tosenrium](https://www.linkedin.com/in/tosenrium/)

---

*This project is a practical automation demonstrator showcasing workflow engineering and quality-control management for AI data annotation operations.*
