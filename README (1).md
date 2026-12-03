# Section 02: Sales Data Pipeline

## Overview

A guided practical exercise from the official n8n Academy N8N101 course, Section 2. The workflow retrieves sales orders, transforms records and submits order data, regional analysis and a CSV report to the Academy API.

## Workflow architecture

Manual Trigger → HTTP Request → Split Out → Edit Fields

- Order submission: Aggregate Orders → Send Orders.
- Regional analysis: IF (delivered orders) → Summarize by Region → Rename Fields → Aggregate Regions → Send Analysis.
- CSV reporting: Regional summaries → Set Report Metadata → Convert to CSV → Send Report.
- Non-delivered orders are excluded from regional analysis.

## Skills demonstrated

- REST API integration and HTTP Header Authentication
- Array splitting and JSON expressions
- Order total calculation (quantity × unit price)
- Conditional branching and regional sum, count and average calculations
- Aggregation, field mapping, timestamps and CSV binary uploads

## Setup

1. Import `workflow.json` into n8n.
2. Configure your own authorized Academy Header Auth credential in all four HTTP Request nodes.
3. Replace `YOUR_ASSESSMENT_ID` in all four HTTP headers and the report metadata node with your own assessment ID.
4. Review the Academy endpoints and expected field names before executing. The workflow submits data to the Academy service.

## Public export notes

Private identifiers and credential references were removed. An unrelated unconfigured Slack action and an empty metadata assignment were removed. The misspelled average field mapping was corrected to `average_order_total`; verify the expected API schema against the course instructions. The public export has not been execution-tested and requires valid Academy access.

## Learning resource

[n8n Academy](https://learn.n8n.io/)
