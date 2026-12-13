# Marketing AI: n8n marketing automation system

Four connected n8n workflows that take a campaign brief to drafted content, send approved newsletters, follow up new leads and report on the week. A person approves every piece of campaign content before it goes out.

Built by **Igbokwe Winifred Adannia**, AI Automation Specialist, [iworkRemote Digitals](#author).

**Stack:** n8n · Airtable · Groq API · Gmail · Slack · webhooks · JavaScript

## The problem

Small businesses lose hours writing posts, copying leads into spreadsheets, remembering to follow up and pulling weekly numbers. This system handles the repeat work and leaves the judgement calls to a person.

## How it fits together

```mermaid
flowchart LR
    B[Campaign brief] --> W1[1. Content Engine] --> C[(Content: Draft)]
    C --> H{Human approval}
    H --> W2[2. Publish] --> N[Newsletter or manual post]
    F[Website form] --> W3[3. Lead Capture and Nurture] --> L[(Leads)]
    C --> W4[4. Weekly Report]
    L --> W4
    W4 --> O[Owner email and Slack]
```

## Workflows

### 1. Content Engine
A new row in the `Briefs` table produces 3 LinkedIn posts, 1 newsletter and 3 captions, saved as drafts, with a Slack alert.

`Airtable trigger → Config → Groq → Parse JSON → Save drafts → Slack`

[Workflow JSON](workflows/01-content-engine.json)

### 2. Publish Approved Content
Every 30 minutes, picks up rows marked `Approved`. Newsletters go to active subscribers with an unsubscribe link (one newsletter per run, capped at 400 recipients). Captions are marked `Ready for Manual Post`. LinkedIn auto-posting nodes are included but not yet connected.

![Publish Approved Content](screenshots/02-publish-approved-content.png)

[Workflow JSON](workflows/02-publish-approved-content.json)

### 3. Lead Capture and Nurture
A webhook validates the email, skips duplicates, saves the lead, alerts Slack and writes a personalised 3-email sequence (day 0, day 2, day 5). The lead's status is re-checked before emails 2 and 3, so converted or unsubscribed people stop receiving them. Unsubscribing takes a confirm click, so email link scanners cannot do it by accident.

![Lead Capture and Nurture](screenshots/03-lead-capture-and-nurture.png)

[Workflow JSON](workflows/03-lead-capture-and-nurture.json)

### 4. Weekly Report
Mondays at 8am, totals the last 7 days of published content and new leads, has Groq write a plain-language summary, emails it to the owner and posts a snapshot to Slack.

![Weekly Report: successful test run](screenshots/04-weekly-report.png)

[Workflow JSON](workflows/04-weekly-report.json)

## Design choices

- **Human in the loop:** campaign content starts as `Draft` and nothing is sent from it until approved.
- **One `Config` node per workflow:** client name, brand voice, audience and destinations are edited there.
- **Failure handling:** Groq and most Gmail calls retry up to 3 times; invalid AI JSON stops the run with a clear error.
- **Guardrails in prompts:** the model is told not to invent statistics, testimonials or prices.

## Setup

See [docs/SETUP.md](docs/SETUP.md) for the Airtable tables, credentials and test steps.

## Known limitations

- LinkedIn posting is not wired in, so approved LinkedIn rows stay `Approved`.
- A failed newsletter send does not stop the row being marked `Published`.
- If several briefs arrive in the same polling minute, only one is processed correctly.
- The lead webhook has no spam protection or authentication.
- Lead nurture emails are AI-written and sent without review.
- Engagement figures are entered by hand in Airtable.

## Author

**Igbokwe Winifred Adannia (Wini)**
Executive Operations Assistant and AI Automation Specialist, iworkRemote Digitals
