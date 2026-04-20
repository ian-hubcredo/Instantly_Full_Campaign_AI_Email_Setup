# My Workflow 40

## Overview

A complete end-to-end Instantly email campaign automation. When new leads appear in a Google Sheet (via trigger or parent workflow), it filters approved prospects, generates a personalized 3-email sequence using GPT-4o for each company, creates a new Instantly campaign with the AI-generated emails as the sequence, adds all approved leads to the campaign, optionally activates it, and logs everything to a Google Sheet. Rejected leads are tracked separately with rejection reasons. This is the most complete version of the Instantly campaign creation workflow.

## How It Works

```
Google Sheets Trigger (new leads) -> Filter Approved Prospects (company + persona + email) -> Take first for email generation -> GPT-4o generates 3-email sequence -> Parse email JSON -> Create Instantly Campaign with sequences -> Extract campaign ID -> Attach ID to all leads -> Add each lead to campaign -> Validate -> Activate campaign -> Log to Google Sheets -> Summary
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Google Sheets Trigger\nNew Leads"] --> B["Filter\nApproved Prospects"]
    A --> C["Show\nRejected Leads"]
    B --> D["Take First Lead\nfor Email Template"]
    D --> E["GPT-4o\nGenerate 3-Email\nSequence"]
    E --> F["Parse Email\nJSON Response"]
    F --> G["Instantly API\nCreate Campaign\nwith Sequences"]
    G --> H["Extract\nCampaign ID"]
    H --> I["Attach ID\nto All Leads"]
    I --> J["Instantly API\nAdd Each Lead"]
    J --> K["Validate\nLead Addition"]
    K --> L["Activate\nCampaign"]
    L --> M["Log to\nGoogle Sheets"]

    style A fill:#1B3A4B,color:#fff
    style E fill:#2C5F7C,color:#fff
    style G fill:#3D5A80,color:#fff
    style J fill:#4A6D7C,color:#fff
    style M fill:#274C36,color:#fff
```

## Integrations

- **Google Sheets** - Lead source (trigger) and campaign logging
- **OpenAI (GPT-4o)** - Personalized 3-email sequence generation
- **Instantly** - Campaign creation, lead loading, and activation (API V2)

## Setup

1. Import `My_workflow_40.json` into your n8n instance.
2. Configure credentials for Google Sheets, OpenAI, and Instantly.
3. Update the Google Sheet document ID for the lead source and logging sheet.
4. Customize the email generation prompt with your company details and value proposition.
5. Enable the Activate Campaign node when ready to go live (currently disabled for safety).
6. Activate the workflow.
