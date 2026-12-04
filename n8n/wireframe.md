# Wireframe: clay-to-sheet

File: `n8n/clay-to-sheet.json`. Draft only. Import, set the sheet and credential in the n8n UI, test, then activate.

## Flow

```
Clay (People C-Suite)
   | POST, one JSON object
   v
[Webhook] clay-leads
   v
[Clean Fields]   trim 7 fields from $json.body, missing = ""
   v
[Set Route]      route + reasons
   v
[Append to Leads]  Google Sheet "AURA Kenya n8n Leads", tab "Leads"
   v
[Route Split]  Switch on route
   |-- hot ------> [Hot Lead]
   |-- other ----> [Other Lead]
   '-- review ---> [Needs Review]
```

## Nodes

| Node | Type | Job |
|---|---|---|
| Webhook | Webhook | POST, path `clay-leads`, no authentication |
| Clean Fields | Set | Trim first_name, last_name, job_title, company, email, linkedin_url, fit_score. Drops any incoming `route` |
| Set Route | Set | Sets `route` and `reasons` from fixed rules |
| Append to Leads | Google Sheets | Append Row, columns in the order below |
| Route Split | Switch | Three outputs: hot, other, review |
| Hot Lead, Other Lead, Needs Review | No Operation | One visible end per route. Nothing is sent |

Sheet headers: first_name, last_name, job_title, company, email, linkedin_url, fit_score, route, reasons.

## Routing

| Condition | route | reasons example |
|---|---|---|
| fit_score, email or company empty | review | missing: email, company |
| fit_score not a number from 0 to 100 | review | score is not a number from 0 to 100 |
| fit_score 70 or more | hot | score 85 is at or above 70 |
| fit_score below 70 | other | score 35 is below 70 |

## Test payloads (made up)

| Case | Body | Expected |
|---|---|---|
| Hot | `{"first_name":"Test","company":"Test Co","email":"test@example.invalid","fit_score":85}` | hot |
| Other | same with `"fit_score":35` | other |
| String score | same with `"fit_score":"85"` | hot |
| Bad score | same with `"fit_score":"abc"` | review |
| Empty body | `{}` | review |

After testing, delete the test rows from the sheet.
