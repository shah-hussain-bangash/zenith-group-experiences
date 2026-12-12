# AI Automation

[Zenith Group Experiences](../README.md) · [Evidence](evidence/README.md)

These companion projects demonstrate automation patterns relevant to Zenith's real estate website and lead operations. The execution reports identify which providers were simulated.

| Workflow | What I built and tested | Evidence |
| --- | --- | --- |
| **AI real estate lead management** | Enquiry intake, duplicate lookup, classification, outreach drafting, and approval before delivery. In four n8n fixture cases, the approved case reached the email and WhatsApp test endpoints, both replay cases updated an existing record and stayed in review, and the incomplete case made no provider calls. | [Workflow setup](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/main/workflows/01-ai-real-estate-lead-management/README.md) · [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/main/workflows/01-ai-real-estate-lead-management/approval-execution.json) |
| **Website uptime monitoring** | Classified healthy, unavailable, and missing-domain inputs. The unavailable fixture generated one alert to a local test sink. | [Execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/main/workflows/16-uptime-monitor/first-execution.json) |
| **Analytics collection** | Mapped GA4, Search Console, PageSpeed, and ranking inputs. Ten n8n fixture runs covered valid inputs and cases such as missing input or upstream errors. | [Collector execution report](https://github.com/shah-hussain-bangash/n8n-ai-automation-portfolio/blob/main/docs/collector-execution-2026-12-04.json) |

These are reproducible portfolio rehearsals using synthetic inputs or responses. The reports cover workflow behavior, including decisions to hold outreach for review. Zenith production usage, provider delivery receipts, and time savings require separate records.
