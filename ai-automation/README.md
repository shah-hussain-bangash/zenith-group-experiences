# AI Automation at Zenith Group

I delivered AI automation projects to Zenith Group for real estate operations. This portfolio includes the Zenith Slack AI Bot export, related CRM workflows, and reproducible n8n execution reports.

[Project evidence](evidence/README.md) · [Zenith Group Experiences](../README.md)

## Featured project · Zenith Slack AI Bot

A Slack mention triggers an n8n workflow, sends the prompt to Gemini, and routes the response back to the originating Slack channel. The uploaded workflow comes from my Zenith AI Bot export. The public copy is sanitized and inactive by default, and its static validation covers **8 nodes and 8 connections**.

```mermaid
flowchart LR
    A["Slack mention"] --> B["n8n routes the event"]
    B --> C["Gemini drafts a reply"]
    C --> D["Reply returns to Slack"]
```

[Project walkthrough](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/README.md) · [Workflow export](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/workflow.json) · [Validation record](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/validation.json)

## Real estate lead and follow-up workflows

### Property enquiry → EspoCRM → sales review

The exported workflow validates enquiries, checks for duplicates in EspoCRM, and drafts a response for sales review before email or WhatsApp outreach. The public export documents the node configuration and review steps. [EspoCRM lead workflow](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/20-espocrm-lead-management/README.md)

### Customer reply → CRM follow-up

The email workflow looks up the lead, records the reply, and routes intent to a CRM update, follow-up task, or meeting review. [EspoCRM reply workflow](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/21-espocrm-email-reply-management/README.md)

## Reproducible n8n results

- **Lead approval:** In **4 local Odoo-variant fixture cases**, only the approved new enquiry reached the email and WhatsApp test endpoints. Two replays updated the existing record and stayed in review. The incomplete enquiry made no provider calls. [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/approval-execution.json)
- **Website monitoring:** A controlled HTTP 503 response produced **one alert** in the local test sink. The healthy and missing-domain cases were classified separately. [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/16-uptime-monitor/first-execution.json)
- **Analytics collection:** **10 local fixture runs** exercised GA4, Search Console, PageSpeed, and ranking collectors. [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/collector-execution-2026-12-04.json)

The public Zenith bot and EspoCRM records document the uploaded workflows. The execution numbers above come from separate local rehearsals with simulated providers. [Evidence and scope](evidence/README.md)
