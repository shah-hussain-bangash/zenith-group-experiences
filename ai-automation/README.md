# AI Automation at Zenith Group

I delivered AI automation projects for Zenith Group. My public n8n portfolio contains **24 uploaded workflow exports** covering real estate lead handling, customer communication, website production, content publishing, and site monitoring.

[Workflow evidence](evidence/README.md) · [Zenith Group Experiences](../README.md)

## Advanced workflows to review first

### Multi-site traffic monitoring and orchestration

This pair addresses reporting across multiple websites. The master workflow reads an active-site list and calls five collectors for **GA4, Search Console, uptime, PageSpeed, and keyword rankings**. The multi-site traffic export discovers properties across accounts, prepares daily, weekly, and monthly views, writes to Sheets, and prepares Slack reporting.

**Original n8n gallery design.** It shows the planned reporting architecture, including Power BI. The illustrated site count and dashboard values are design examples. The uploaded workflow and collector reports define the tested scope.

[![Original n8n architecture for multi-site traffic monitoring with collector workflows, Sheets, reporting, and alerts](https://raw.githubusercontent.com/shah-hussain-bangash/n8n-ai-automation-portfolio/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/traffic-designs/sheets-based-traffic-architecture.png)](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/traffic-designs/sheets-based-traffic-architecture.png)

[Master Traffic Orchestrator](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/19-master-traffic-orchestrator/README.md) · [Orchestrator JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/19-master-traffic-orchestrator/workflow.json) · [Multi-site Traffic Monitoring](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/24-multi-site-traffic-monitoring/README.md) · [Monitoring JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/24-multi-site-traffic-monitoring/workflow.json) · [Collector execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/collector-execution-2026-12-04.json)

### AI lead qualification and CRM follow-up

The Odoo workflow validates intake, checks for duplicate records, prepares AI-assisted classification and outreach, and routes drafts to sales for approval. The EspoCRM email workflow handles a related problem by mapping inbound replies to lead activity, tasks, or meeting review.

**Original n8n gallery design.** It shows the proposed Odoo architecture. Some lead-source adapters and the Power BI connection require separate configuration. A native rehearsal against disposable Odoo verified lead creation and replay against the same record.

[![Original n8n and Odoo lead architecture with validation, duplicate checks, AI drafting, and human approval](https://raw.githubusercontent.com/shah-hussain-bangash/n8n-ai-automation-portfolio/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/lead-designs/odoo-crm-automation.png)](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/lead-designs/odoo-crm-automation.png)

[Odoo lead workflow](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/README.md) · [Odoo workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/workflow.json) · [EspoCRM reply workflow](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/21-espocrm-email-reply-management/README.md) · [EspoCRM reply JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/21-espocrm-email-reply-management/workflow.json) · [Native Odoo rehearsal](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/pull/1)

### Human-reviewed social publishing

The workflow selects content from Sheets, drafts with Anthropic, routes the draft through Telegram review, and includes Google Drive media retrieval and a LinkedIn publishing path. The Facebook and Instagram branches are drafts.

**Original n8n gallery design.** The graphic illustrates the intended approval and revision loop. The export describes the configured steps and their review requirements.

[![Original n8n social publishing design with draft generation, Telegram review, and approved publishing](https://raw.githubusercontent.com/shah-hussain-bangash/n8n-ai-automation-portfolio/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/social-designs/approval-based-social-publishing.png)](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/social-designs/approval-based-social-publishing.png)

[Social Media Post Automation](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/22-social-media-post-automation/README.md) · [Social publishing JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/22-social-media-post-automation/workflow.json)

## Additional workflow visuals

### Zenith Slack AI Bot

Staff can ask the assistant from Slack. n8n routes the message to Gemini and returns the reply to the originating channel.

![Zenith Slack AI Bot workflow from Slack mention to Gemini response and back to Slack](images/zenith-slack-ai-bot.png)

[Workflow configuration](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/README.md) · [Validation record](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/validation.json)

### Real Estate Lead Approval

The workflow checks for duplicate enquiries in Odoo and routes drafted outreach to a reviewer before sending.

[![Original n8n canvas with lead intake, duplicate handling, AI drafting, and approval nodes](images/n8n-lead-intake-and-approval.jpeg)](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/workflow-screenshots/lead-intake-and-approval.jpeg)

*Original n8n gallery screenshot. This historical canvas shows the Google Sheets variant. The linked configuration and local test report below cover the Odoo variant.*

<details>
<summary>See the simplified Odoo flow</summary>

![Real estate lead workflow showing validation, duplicate checks, sales approval, and separate approved and held paths](images/real-estate-lead-approval.png)

</details>

[Workflow configuration](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/README.md) · [Local fixture results](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/approval-execution.json)

### Website Uptime Monitoring

The local rehearsal exercised HTTP 200, HTTP 503, and missing-domain cases. The 503 fixture recorded one alert.

![Website uptime workflow showing up, down, and missing-domain paths](images/website-uptime-monitoring.png)

[Workflow configuration](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/16-uptime-monitor/README.md) · [Local fixture results](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/16-uptime-monitor/first-execution.json)

### Social Publishing Review

[![Original n8n gallery design showing scheduled social content drafting and Telegram approval](images/n8n-social-publishing-flow.png)](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/images/social-designs/social-publishing-text-flow.png)

*Design reference from the n8n gallery. It illustrates drafting, review, and publishing decisions.*

[Social Media Post Automation workflow](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/22-social-media-post-automation/README.md)

## What these projects address

| Business area | Problem addressed |
| --- | --- |
| Sales and CRM | Duplicate enquiries, inconsistent qualification, and missed follow-ups |
| Customer and staff communication | Repetitive messages and replies spread across inboxes and chat |
| Website production | Repeated setup work for WordPress pages and Elementor layouts |
| Content and social publishing | Manual handoffs between drafting, review, media, and publishing |
| Website monitoring and analytics | Repeated reporting across sites and delayed visibility into downtime |

The catalog below maps each uploaded project to the business problem it addresses. The exports document workflow design and configuration. Links to execution reports identify the workflows exercised in controlled rehearsals.

## Lead management and sales operations

- **Unqualified or duplicate property enquiries.** Validates intake, checks Odoo for duplicates, drafts outreach, and routes it for sales approval. [AI Real Estate Lead Management](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/workflow.json)
- **Follow-ups and sales activity spread across tools.** Scores spreadsheet leads, routes outreach for approval, and writes activity records. [Lead Management, Outreach and Reporting](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/02-lead-management-and-reporting/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/02-lead-management-and-reporting/workflow.json)
- **Manual lead tracking in Google Sheets.** Checks for duplicates, updates lead rows, and records approval and follow-up status. [Google Sheets Lead CRM](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/06-google-sheets-lead-crm/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/06-google-sheets-lead-crm/workflow.json)
- **Inconsistent handling of new property enquiries.** Uses structured AI outputs and a sales approval step. WhatsApp and Power BI destinations require configuration. [Real Estate Lead Agent](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/07-real-estate-lead-agent/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/07-real-estate-lead-agent/workflow.json)
- **Facebook leads reaching sales late or in duplicate.** Maps ad enquiries to Odoo opportunities, with duplicate checks, lead scoring, and notifications. [Facebook Leads to Odoo CRM](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/12-facebook-leads-to-odoo/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/12-facebook-leads-to-odoo/workflow.json)
- **Repeat data entry between website enquiries and EspoCRM.** Looks up and updates lead records, then routes drafted email and WhatsApp follow-up for approval. [EspoCRM Lead Management](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/20-espocrm-lead-management/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/20-espocrm-lead-management/workflow.json)

## Customer communication and internal support

- **Customer replies getting lost in a shared inbox.** Classifies replies, looks up the lead, records activity, and routes the next action. [AI Email Reply Management](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/03-email-reply-management/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/03-email-reply-management/workflow.json)
- **Manual WhatsApp template campaigns.** Processes form or CSV entries and records template-send statuses. [WhatsApp Template Campaigns](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/04-whatsapp-template-campaigns/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/04-whatsapp-template-campaigns/workflow.json)
- **Repetitive WhatsApp enquiries.** Uses a Gemini agent with conversation memory and configured spreadsheet tools to draft and return replies. [WhatsApp Customer Service Agent](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/11-whatsapp-customer-service-agent/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/11-whatsapp-customer-service-agent/workflow.json)
- **Staff switching tools to ask an AI assistant.** Receives Slack mentions, passes them to Gemini, and returns the reply in Slack. [Zenith Slack AI Bot](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/13-zenith-slack-ai-bot/workflow.json)
- **Email replies left outside EspoCRM.** Logs replies against the lead and uses intent to route status updates, tasks, or meeting handling. [EspoCRM Email Reply Management](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/21-espocrm-email-reply-management/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/21-espocrm-email-reply-management/workflow.json)
- **Manual outbound call tracking.** Checks contact status, requests a call through the voice-provider integration, and updates the lead row. [AI Outbound Call Agent](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/23-ai-outbound-call-agent/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/23-ai-outbound-call-agent/workflow.json)

## Website production

- **Repetitive WordPress and Elementor page setup.** Accepts page details and layout data, then calls WordPress and a configured layout-save endpoint. [WordPress Elementor Subworkflow](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/08-wordpress-elementor-subworkflow/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/08-wordpress-elementor-subworkflow/workflow.json)
- **Turning screenshot references into website changes.** Accepts screenshots in chat and delegates the proposed Elementor work to a configured workflow. [Elementor Chat Agent](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/09-elementor-chat-agent/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/09-elementor-chat-agent/workflow.json)

## Content production and publishing

- **Manual coordination of video generation and delivery.** Submits a video generation request, polls the job, saves the output to Drive, and sends a notification. [AI Video Generation and Delivery](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/05-ai-video-generation/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/05-ai-video-generation/workflow.json)
- **Repeated drafting and review of social posts.** Selects a topic, drafts copy with Gemini, and routes it to Telegram review before the LinkedIn publishing steps. [AI Post Generator and Publisher](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/10-ai-post-generator-publisher/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/10-ai-post-generator-publisher/workflow.json)
- **Coordinating copy, approval, and media for social publishing.** Uses sheet-based planning, Anthropic drafts, Telegram review, and a LinkedIn publishing path. Facebook and Instagram branches are drafts. [Social Media Post Automation](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/22-social-media-post-automation/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/22-social-media-post-automation/workflow.json)

## Website monitoring, SEO, and analytics

- **Manual daily GA4 reporting.** Maps recent traffic metrics into dated website rows. [GA4 Daily Collector](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/14-ga4-daily-collector/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/14-ga4-daily-collector/workflow.json)
- **Manual daily Search Console reporting.** Records daily Google Search performance by site. [GSC Daily Collector](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/15-gsc-daily-collector/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/15-gsc-daily-collector/workflow.json)
- **Website outages going unnoticed.** Checks HTTP availability, classifies the result, and records a downtime alert. [Website Uptime Monitor](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/16-uptime-monitor/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/16-uptime-monitor/workflow.json)
- **Mobile performance regressions across websites.** Records PageSpeed scores and timing metrics by site and date. [PageSpeed Performance Monitor](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/17-pagespeed-monitor/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/17-pagespeed-monitor/workflow.json)
- **Manual tracking of keyword visibility.** Matches search results to the site domain and records the observed rank. [Keyword Ranking Collector](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/18-keyword-ranking/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/18-keyword-ranking/workflow.json)
- **Running site health and reporting checks separately.** Coordinates collectors for active sites and routes aggregated status to Slack. [Master Traffic Orchestrator](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/19-master-traffic-orchestrator/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/19-master-traffic-orchestrator/workflow.json)
- **Traffic reporting spread across multiple websites and accounts.** Combines analytics and Search Console summaries across sites and prepares consolidated reports. [Multi-site Traffic Monitoring](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/24-multi-site-traffic-monitoring/README.md) · [Workflow JSON](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/24-multi-site-traffic-monitoring/workflow.json)

## Reproducible n8n results

- **Lead approval:** In **4 local Odoo-variant fixture cases**, only the approved new enquiry reached the email and WhatsApp test endpoints. Two replays updated the existing record and stayed in review. The incomplete enquiry made no provider calls. [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/01-ai-real-estate-lead-management/approval-execution.json)
- **Website monitoring:** A controlled HTTP 503 response produced **one alert** in the local test sink. The healthy and missing-domain cases were classified separately. [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/workflows/16-uptime-monitor/first-execution.json)
- **Analytics collection:** **10 local fixture runs** exercised GA4, Search Console, PageSpeed, and ranking collectors. [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/ae59cb9baeadea057c7bd07f6c687e28059a2c4a/docs/collector-execution-2026-12-04.json)

The public Zenith bot and EspoCRM records document the uploaded workflows. The execution numbers above come from separate local rehearsals with simulated providers. [Evidence and scope](evidence/README.md)
