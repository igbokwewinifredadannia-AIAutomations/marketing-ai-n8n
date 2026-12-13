# Setup

## 1. Airtable
Create one base with these tables. Names must match exactly.

| Table | Fields |
|---|---|
| Briefs | Campaign Name, Offer, Audience, Goal, Tone, CTA Link, Created (created time) |
| Content | Title, Channel (LinkedIn, Newsletter, Caption), Subject, Body (long text), Campaign, Status (Draft, Approved, Published, Ready for Manual Post), Published At (date and time), Engagement (number) |
| Leads | Name, Email, Company, Interest, Status (New, Nurturing, Nurture Complete, Converted, Unsubscribed), Email 1 Sent (date and time), Created (created time) |
| Subscribers | Email, Subscribed (checkbox) |

## 2. Credentials
Credentials are not included in the JSON. Create and select them in n8n after importing.

| Service | Credential type | Used in |
|---|---|---|
| Airtable | Personal access token | All four |
| Groq | Groq API (workflow 1); Header Auth, `Authorization: Bearer <key>` (workflows 3 and 4) | 1, 3, 4 |
| Gmail | OAuth2 | 2, 3, 4 |
| Slack | Slack API | All four |

## 3. Import and configure
1. In n8n, choose **Import from file** for each file in `workflows/`.
2. Replace `YOUR_AIRTABLE_BASE_ID` in every Airtable node and trigger.
3. Edit the `Config` node in each workflow. In workflows 2 and 3, set `webhook_base_url` to your n8n production webhook URL, or unsubscribe links will not work.
4. Set the workflow timezone for the weekly report.
5. Publish workflow 3 too if you send newsletters, because it serves the unsubscribe page.

## 4. Test
- **Content:** add a row to `Briefs` and check for 7 drafts.
- **Newsletter:** add yourself to `Subscribers`, tick `Subscribed`, approve the newsletter draft.
- **Lead:**

```bash
curl -X POST https://YOUR-N8N-DOMAIN/webhook/lead-capture \
  -H "Content-Type: application/json" \
  -d '{"name":"Test Lead","email":"you@example.com","company":"Example Co","interest":"Automation"}'
```

- **Report:** run workflow 4 manually.
