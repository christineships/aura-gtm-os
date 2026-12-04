# n8n: AURA Kenya automation

Read the root CLAUDE.md first. Its rules apply here: cite sources, never invent numbers, no em dashes, ask before sending or publishing, log every change in `work-log/YYYY-Www.md`.

## Setup
- n8n Cloud, 14-day free trial, one instance. There is no staging instance.
- Never change live workflows. Write importable JSON files in `n8n/`. The owner reviews, imports and activates them.
- Keep instance URLs, webhook URLs, Sheet IDs, credential IDs and API keys out of every repo file.
- Node.js and npx are not installed, so n8n-mcp cannot start. Write standard n8n Cloud workflow JSON by hand.
- Skills: read `using-n8n-mcp-skills` first, then the matching n8n-* skill.
- Reference repos: czlonkowski/n8n-mcp and czlonkowski/n8n-skills.

## Scope (Week 4)
- In scope: one workflow, `n8n/clay-to-sheet.json`, the Clay to Google Sheets lead router. Layout is in `n8n/wireframe.md`.
- Out of scope until a sending tool is live: reply handling, HubSpot reply sync, Friday feedback loop, 60-day re-queue, wrong-person routing, suppression sync. `aura-replies.json` is a parked draft.
- Out of scope for good: inbound demo requests. They run in HubSpot and Clay (Workflow 1). Do not duplicate them.

## Workflow: clay-to-sheet
- Trigger: Webhook, POST, path `clay-leads`, authentication None. Clay sends one JSON object per call from the `People (C-Suite)` table.
- Clay removes empty values, so a missing key means the same as an empty one.
- Destination: Google Sheet `AURA Kenya n8n Leads`, tab `Leads`. Append Row for every call, no dedupe.
- Headers, in order: first_name, last_name, job_title, company, email, linkedin_url, fit_score, route, reasons.
- fit_score comes from a Clay formula column: 85 for verified C-suite or Heads, 35 for assistants or gatekeepers, blank if Work Email or company data is missing.
- n8n sets route and reasons. Ignore any route Clay sends.
- Routing, no AI node and no API key:
  - review: fit_score, email or company is empty after trimming, fit_score is not a number from 0 to 100, or the body is empty or malformed.
  - hot: fit_score is 70 or more. other: fit_score is below 70.
  - Never guess a score. A numeric string like "85" counts as 85.
- reasons uses fixed phrases only, for example "score 85 is at or above 70" or "missing: email, company".
- Each route ends in its own node: Hot Lead, Other Lead, Needs Review.

## Build rules
- Prefer native nodes (Webhook, Set, Switch, Google Sheets, No Operation). Add a Code node only with a "Why Code:" note.
- Set parameters explicitly. Read webhook data from `$json.body`.
- Credentials: Google Sheets OAuth2, picked by name in the n8n UI after import. Never write them into the JSON.
- Check templates and node docs before building. Validate the JSON before handing it over.
- Python imports do not work in Code nodes on Cloud. Use JavaScript.

## Automatic actions
- n8n only appends rows to the sheet. It sends no email or LinkedIn message, creates no HubSpot record and posts to no Slack channel. Anything more needs the owner's approval first.

## Testing and logging
- Use made-up payloads only (for example Test Co, test@example.invalid). No real Clay rows in the repo.
- Test: score 85, score 35, string "85", "abc", empty body. Check each branch, then delete the test rows from the sheet.
- Log every n8n change in the current work log.

## Known risks and open items
- The webhook has no authentication. Keep its URL private. Header Auth can be added later.
- A malformed JSON body may be rejected by n8n before the workflow runs.
- No error handling yet. A failed Sheets append still returns 200 to Clay. Use `n8n-error-handling` next.
