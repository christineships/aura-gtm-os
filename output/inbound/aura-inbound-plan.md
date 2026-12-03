# AURA Kenya: Week 3 Inbound Workflow Plan

**Status:** DRAFT plan of 2026-11-27, partly built. As of 2026-12-03 the owner has built and live-verified the HubSpot part (properties, KES, 6-stage pipeline, segment, form, Workflow 1 with webhook, 10-minute delay and 3-way branch) and the Clay table `Demo Form: ICP Fit Check` with the `HubSpot: Update Object` write-back. Workflow 2 and the reports are not built. The as-built setup is recorded in `context/docs/gtm-system.md` (Inbound Demo Request Path) and `work-log/2026-W48.md`. Where this plan and the live setup differ, the live setup wins.
**As-built Clay columns (exact headers):** `Webhook`, `Email`, `Hubspot Record ID`, `Company Domain`, `Enrich company`, `Name`, `Employee Count`, `Industry`, `Country`, `ICP Fit`, `ICP Reason`, `HubSpot: Update Object`. These replace the column names in sections 3.2 to 3.6, and `ICP Fit` accepts ISO country codes (`KE`, `NG`, `GH`). The partner-match and broker helper columns in section 3.3 are not among the live headers.
**Scope:** every inbound demo request (form fill) from the AURA Kenya website, from submission to a qualified deal.
**Sources:** `CLAUDE.md`, `context/icp/icp.md`, `context/icp/personas.md`, `context/messaging/facts.md`, `context/docs/research/company.md`, `competitors.md`, `customers.md`, and the W1 spec at `output/campaigns/sister-entity-insurer-expansion/workflow-spec.md` (partner handling, Kenya-office rule, broker exclusion).

## 0. Read this first (assumptions and open items)

| # | Item | Status |
|---|---|---|
| 1 | **Site name.** You wrote aura.services. The research (`company.md`) says the current site is aurasos.com/en-ke and aura.services is the older domain. This plan only needs the form, so the domain does not matter, but use the live Kenya form. | Check |
| 2 | **Deal values are planning placeholders, not facts.** AURA publishes no price (`company.md` > Pricing model; `facts.md`: never quote a price). The KES values in section 2.3 are INFERRED round numbers so the pipeline report works. Replace them with your real pricing. Never use them in copy. | Owner to confirm |
| 3 | **Existing partners go to `Needs review`, not `Doesn't meet criteria`.** This follows the W1 spec: a domain match would drop a whole group, but an unserved sister division of Old Mutual, SanlamAllianz or ICEA Lion can still be a buyer. You asked for an "exclusion/existing-partner check". The check is automatic and no deal is created until a person clears it. To make it a hard exclusion, change one line (section 3.5, rule 1). | Owner to confirm |
| 4 | **Partner domains are unverified.** `oldmutual.co.ke`, `sanlamallianz.com`, `sanlam.co.ke` and `icealion.com` come from the W47 Exclusions CSV. `customers.md` also cites `ke.sanlamallianz.com`. The sub-domain match covers that one. Verify the rest. | Verify |
| 5 | **"Large commercial fleets/logistics"** cannot be detected from industry alone. The headcount band (51 to 5,000) is the only size test. Fleet size is not checked. | Known gap |
| 6 | **Other industries** (employee wellness, facilities, telematics and similar) are listed on AURA's site but have no named Kenyan buyer (`icp.md`). They go to `Needs review`, not `Doesn't meet criteria`. | Owner to confirm |
| 7 | **SLA times** (4 business hours, 1 business day) and **deal probabilities** are sensible defaults, not from research. | Adjust |
| 8 | **HubSpot and Clay menu names change.** Where I am not sure of a label, I give the likely name and a fallback. | Check on screen |
| 9 | **Pipeline naming.** `context/docs/gtm-system.md` (node 3C) lists a different set of enterprise stages. This plan uses the 6 stages you specified. Reconcile later. | Later |

## 1. ICP qualification rules for inbound demo requests

A request is judged on five facts: country, headcount, industry, partner status and type of requester. Rules run top to bottom in Clay and the first match wins (section 3.5).

| Test | Rule | Outcome if failed | Source |
|---|---|---|---|
| Existing partner | Domain is `oldmutual.co.ke`, `sanlamallianz.com`, `sanlam.co.ke` or `icealion.com` (or a sub-domain of one) | `Needs review`, reason "Existing partner" | W1 spec section 2; `customers.md`; `facts.md` |
| Broker or agent | Company name or industry contains "broker" | `Doesn't meet criteria` | `icp.md` Additional Exclusion |
| Country | Kenya. Any Kenyan office counts, including groups headquartered in South Africa | Known and not Kenya: `Doesn't meet criteria`. Blank: `Needs review` | `icp.md` Layer 1; owner decision 2026-11-20 |
| Headcount | 51 to 5,000 employees | Known and outside band: `Doesn't meet criteria`. Blank: `Needs review` | W1 spec section 2 (band is INFERRED) |
| Industry | Insurance, Banking, Financial Services, or large commercial fleets and logistics | Any other industry: `Needs review` | `icp.md` Tier 1A and 1B |
| Requester type | Business email or a company website that resolves to a domain | Free email (gmail.com and similar) with no website: `Needs review` | `icp.md` Not a fit (individuals) |
| Supply side | Security guarding and ambulance firms are suppliers, not buyers | Falls into the industry test above, so `Needs review`. Route to network onboarding by hand | `icp.md` Not a fit |

All tests pass: `Meets criteria`.

## 2. HubSpot setup

Do all of this in order. Admin rights are required.

### 2.1 Default currency: KES

1. Settings (gear) > **Data Management** > **Currencies**.
2. Set **Default currency** to **Kenyan Shilling (KES)**. Leave other currencies off.
3. Check: open any test deal. The Amount field shows KES.

### 2.2 Contact properties

Settings > **Properties** > Object **Contacts** > **Create property**. Group: **Contact information** (or create a group called `Inbound qualification`).

| Label | Internal name | Field type | Options or rules |
|---|---|---|---|
| `ICP fit` | `icp_fit` | **Dropdown select** | Three options, exactly: `Meets criteria`, `Doesn't meet criteria`, `Needs review`. No default value. |
| `ICP reason` | `icp_reason` | **Multi-line text** | Free text. Written only by Clay. Filled for every outcome. |

Notes:
- Internal values for the options are created from the labels. After saving, open the property and check the internal values. Write them down. Clay may need them (section 3.7).
- Make both properties **read-only for reps** if your plan allows it, so the Clay result is not overwritten. If not, add a line to the team guide: do not edit.
- Optional, not required: a **Lead status** value `Unqualified` is already in HubSpot by default. Workflow 1 uses it.

### 2.3 Deal pipeline (6 stages)

Settings > **Objects** > **Deals** > **Pipelines** > **Create pipeline**. Name: `AURA Kenya Inbound`.

| Order | Stage name | Deal probability | Meaning |
|---|---|---|---|
| 1 | `New SQL` | 10% | Sales-qualified, deal just created, no meeting yet |
| 2 | `Discovery Scheduled` | 25% | A discovery call is in the calendar |
| 3 | `Proposal Sent` | 50% | Partner proposal or scoping document sent |
| 4 | `Negotiation` | 75% | Commercial and legal terms under discussion |
| 5 | `Closed Won` | 100% | Signed |
| 6 | `Closed Lost` | 0% | Lost. Require the **Close lost reason** property to be filled |

Probabilities are defaults (item 7 in section 0). Make **Close lost reason** required when moving to `Closed Lost` (pipeline stage settings > required properties).

**Deal values by company size tier (annual contract value, KES). INFERRED placeholders. Replace with real pricing.**

| Tier | Headcount | Default deal amount (KES) | Why this shape |
|---|---|---|---|
| Small | 51–200 | 800,000 | Smallest partner, limited user base |
| Mid | 201–1,000 | 3,000,000 | Roughly 4 times the small tier |
| Large | 1,001–5,000 | 10,000,000 | Roughly 3 times the mid tier |

These are not derived from any AURA figure. The model is a per-user, per-month fee through partners (`company.md`), so the real amount depends on how many users a partner covers. Reps should overwrite the amount once scoping starts.

### 2.4 Active segment: `Needs review`

1. **CRM > Lists > Create list** > **Contact-based** > **Active list** (it updates by itself).
2. Name: `Needs review: inbound ICP`.
3. Filter: **ICP fit** is **Needs review**.
4. Add a second filter group only if you want to hide handled records: **Lead status** is none of `Unqualified`, `Qualified`.
5. Check: set `ICP fit` on a test contact to `Needs review`. It appears in the list within about a minute.

## 3. Clay inbound table

Create a new Clay table (not inside the W47 workbook): **`Inbound Demo Requests`**. Auto-run: **on** for this table (it must act within minutes), but every paid column has the run condition shown below.

### 3.1 How a request reaches Clay

HubSpot Workflow 1 sends the contact's fields to this table's **webhook URL** (section 4). In Clay: **+ Add > Import data > Webhook** (the label may read "Monitor webhook" or "Webhook"). Copy the URL and the authentication token. Send the first test with real field names so Clay builds the columns from the payload.

### 3.2 Webhook payload columns (sent by HubSpot)

| Column | Type | HubSpot source property |
|---|---|---|
| `HubSpot Contact ID` | Text | `hs_object_id` |
| `Email` | Text | `email` |
| `First Name` | Text | `firstname` |
| `Last Name` | Text | `lastname` |
| `Job Title` | Text | `jobtitle` |
| `Phone` | Text | `phone` |
| `Company Name` | Text | `company` |
| `Website` | Text | `website` |
| `Form Country` | Text | `country` |
| `Message` | Text | the form's message field, if any |
| `Submitted At` | Text | `createdate` |

If the demo form does not ask for company website or country, add both fields to the form first. Without them the ICP check mostly returns `Needs review`.

### 3.3 Helper columns (free formulas)

| Column | Plain English for the formula helper | Formula |
|---|---|---|
| `Email Domain` | The part of the email after the @, lowercase | `(({{Email}} \|\| "").split("@")[1] \|\| "").toLowerCase().trim()` |
| `Website Domain` | The website with protocol, www and path removed, lowercase | `(({{Website}} \|\| "").toLowerCase().replace(/^https?:\/\//, "").replace(/^www\./, "").split(/[\/?#]/)[0]).trim()` |
| `Free Email?` | True if the email domain is a free mail provider | `["gmail.com","yahoo.com","outlook.com","hotmail.com","icloud.com","proton.me","protonmail.com"].includes({{Email Domain}})` |
| `Domain` | The website domain if present, otherwise the email domain unless it is a free provider | `{{Website Domain}} \|\| ({{Free Email?}} ? "" : {{Email Domain}})` |
| `Partner Match` | The partner domain that matched, blank if none | `["oldmutual.co.ke","sanlamallianz.com","sanlam.co.ke","icealion.com"].find(d => {{Domain}} === d \|\| {{Domain}}.endsWith("." + d)) \|\| ""` |

If you copy the formulas out of this Markdown table, remove the backslashes before the pipe characters.

### 3.4 Enrichment (paid, one per row)

| Column | Action | Run condition | Output used |
|---|---|---|---|
| `Company Enrichment` | **Enrich Company** from domain (Clay's company enrichment; likely name "Enrich Company" or "Company enrichment waterfall") | `{{Domain}} !== ""` | Employee Count, Industry, Country (location) |
| `Employee Count` | Formula unpacking the enrichment field | n/a | number, or blank |
| `Industry` | Formula unpacking the enrichment field | n/a | text, or blank |
| `Country Final` | Formula, form country first, enrichment second | n/a | text, or blank |

Column formulas (adjust the field paths to the enrichment's real output names):

- `Employee Count`: `Number({{Company Enrichment}}?.employee_count) || ""`
- `Industry`: `{{Company Enrichment}}?.industry || ""`
- `Country Final`: `({{Form Country}} || {{Company Enrichment}}?.country || "").trim()`

Prove on 3 rows you can judge before turning auto-run on.

### 3.5 `ICP Fit` and `ICP Reason`

First, three more helper columns:

| Column | Formula |
|---|---|
| `Is Kenya?` | `/^(kenya\|ke)$/i.test({{Country Final}})` |
| `In Band?` | `{{Employee Count}} !== "" && {{Employee Count}} >= 51 && {{Employee Count}} <= 5000` |
| `Target Industry?` | `/insur\|bank\|financ\|fintech\|logistic\|transport\|freight\|trucking\|courier\|delivery\|fleet\|supply chain/i.test({{Industry}})` |
| `Is Broker?` | `/broker/i.test({{Company Name}} + " " + {{Industry}})` |

**`ICP Fit`** (first match wins; rule 1 is the line to change for a hard exclusion):

```
{{Partner Match}} !== "" ? "Needs review"
: {{Is Broker?}} ? "Doesn't meet criteria"
: ({{Country Final}} !== "" && !{{Is Kenya?}}) ? "Doesn't meet criteria"
: ({{Employee Count}} !== "" && !{{In Band?}}) ? "Doesn't meet criteria"
: ({{Country Final}} === "" || {{Employee Count}} === "" || {{Domain}} === "") ? "Needs review"
: !{{Target Industry?}} ? "Needs review"
: "Meets criteria"
```

For a hard partner exclusion, change the first line to `{{Partner Match}} !== "" ? "Doesn't meet criteria"`.

**`ICP Reason`** (one plain sentence, always filled, written to HubSpot as the reason):

```
{{Partner Match}} !== "" ? "Existing partner domain (" + {{Partner Match}} + "). Check which division is already live before creating a deal."
: {{Is Broker?}} ? "Broker or agent. Brokers are excluded."
: ({{Country Final}} !== "" && !{{Is Kenya?}}) ? "Country is " + {{Country Final}} + ". ICP is Kenya only."
: ({{Employee Count}} !== "" && !{{In Band?}}) ? "Headcount is " + {{Employee Count}} + ". Target is 51 to 5,000."
: {{Domain}} === "" ? "No company domain (free email and no website). Cannot enrich."
: {{Country Final}} === "" ? "Country unknown."
: {{Employee Count}} === "" ? "Headcount unknown after enrichment."
: !{{Target Industry?}} ? "Industry is '" + ({{Industry}} || "unknown") + "', outside the target list. Check fit."
: "Kenya, " + {{Employee Count}} + " employees, " + {{Industry}} + "."
```

Check: send these 3 test payloads and confirm the result before going live.

| Test | Input | Expected `ICP Fit` |
|---|---|---|
| A | Business email at a Kenyan bank with 300 staff | `Meets criteria` |
| B | Email at `oldmutual.co.ke` | `Needs review` (partner) |
| C | Company in the US with 400 staff | `Doesn't meet criteria` |
| D (extra) | gmail address, no website | `Needs review` |

### 3.6 HubSpot write-back (Clay > HubSpot)

Connect the HubSpot account in Clay (**Settings > Connections**). Add two actions. Likely action names are **Create or Update Contact** and **Create or Update Company**; if the labels differ, use the closest "upsert" action.

**Action 1: `Write Contact`**. Run condition: `{{ICP Fit}} !== ""`. Match on **Contact ID** (fallback: Email).

| HubSpot contact property | Clay value |
|---|---|
| Record ID / match key | `{{HubSpot Contact ID}}` |
| `icp_fit` (ICP fit) | `{{ICP Fit}}` |
| `icp_reason` (ICP reason) | `{{ICP Reason}}` |

Do not write email, name or phone back. HubSpot already holds them.

**Action 2: `Write Company`**. Run condition: `{{Domain}} !== "" && {{Company Enrichment}} !== ""`. Match on **Domain**.

| HubSpot company property | Clay value |
|---|---|
| `domain` (match key) | `{{Domain}}` |
| `name` | `{{Company Name}}` |
| `numberofemployees` | `{{Employee Count}}` |
| `country` | `{{Country Final}}` |
| `industry` | Write only if the value is one of HubSpot's fixed industry options (for example `INSURANCE`, `BANKING`). Otherwise leave it blank. |

Association: HubSpot links a contact to a company by matching the email or website domain. After the first test, open the contact and confirm the company is associated. If not, add Clay's "Associate contact with company" action.

### 3.7 Dropdown values check

On the first test, the `icp_fit` value must land as the right option. If HubSpot rejects the label, use the property's **internal value** (noted in section 2.2) in the formula outputs instead and keep the labels in HubSpot.

## 4. HubSpot workflows

Settings > **Automation** > **Workflows** > **Create workflow** > **Contact-based**. Both workflows need **Marketing Hub Pro** or **Operations Hub** features (webhook action, rotate owner, delays). If the plan lacks them, tell me and I will adapt the plan.

### 4.1 Workflow 1: `Demo Request -> MQL`

| Item | Specification |
|---|---|
| Enrolment trigger | **Form submission**: contact submits the AURA Kenya demo request form. |
| Re-enrolment | **Off**. A repeat submission is handled by the owner. |
| Suppression | Contacts whose **Email** contains your own domain, and the test contact list. |

Actions in order:

1. **Set lifecycle stage** to `Marketing qualified lead` (HubSpot only moves lifecycle forward, so a contact already at SQL or later stays put).
2. **Set property** `Lead status` to `New`.
3. **Send a webhook** (POST) to the Clay webhook URL. Method: POST. Authentication: the token Clay shows. Body: **Customize request body**, send all the properties in section 3.2.
4. **Delay** 10 minutes, so Clay can write `icp_fit` back.
5. **If/then branch** on the contact property `ICP fit`:

| Branch | Condition | Actions |
|---|---|---|
| A | `ICP fit` is `Meets criteria` | (a) **Rotate record to owner** among the Kenya BD pool (`{{BD_OWNER_POOL}}`: list the users here). (b) **Create task** "Call within 4 business hours: {first name} {last name}, {company}". Due: 4 business hours. Assigned to the contact owner. Priority High. (c) **Send internal notification** (email, and a Slack message if connected) to the new owner with name, company, `ICP reason` and the message. |
| B | `ICP fit` is `Needs review` | (a) **Set contact owner** to `{{REVIEW_OWNER}}` (RevOps or the GTM owner). (b) **Create task** "Review ICP fit within 1 business day: {company}. Reason: see ICP reason". Due: 1 business day. (c) **Send internal notification** to `{{REVIEW_OWNER}}`. If `ICP reason` contains "Existing partner", also notify the partnership lead `{{PARTNER_LEAD}}`. |
| C | `ICP fit` is `Doesn't meet criteria` | (a) **Set property** `Lead status` to `Unqualified`. (b) No owner, no task. (c) Optional, not built: a polite decline or referral email. Copy needs approval through `/campaign-copy` first. |
| D | **None met** (Clay did not answer) | (a) **Set property** `ICP fit` to `Needs review`. (b) **Set property** `ICP reason` to `Clay did not return a result. Check the Clay table.` (c) Then follow the actions of branch B. |

Branch D is the safety net. A demo request is never silently dropped.

### 4.2 Workflow 2: `SQL -> Deal`

| Item | Specification |
|---|---|
| Enrolment trigger | Contact **lifecycle stage** is `Sales qualified lead` **and** `ICP fit` is `Meets criteria`. |
| Re-enrolment | **Off**. |
| Suppression | Contacts that already have an **associated open deal** (property: Associated deals > number of open deals is greater than 0). |

How a contact reaches SQL: the owner sets lifecycle to `Sales qualified lead` after the first call confirms interest. A `Needs review` contact the reviewer clears should first have `ICP fit` changed to `Meets criteria` by hand, then set to SQL.

Actions in order:

1. **If/then branch** on the associated company's **Number of employees**:

| Branch | Condition | Deal amount (KES) |
|---|---|---|
| Small | 51 to 200 | 800,000 |
| Mid | 201 to 1,000 | 3,000,000 |
| Large | 1,001 to 5,000 | 10,000,000 |
| Unknown | None of the above | 800,000, and the task in step 3 flags "check amount" |

2. In each branch, **Create deal**:
   - Deal name: `{company name} - AURA Kenya inbound`
   - Pipeline: `AURA Kenya Inbound`
   - Stage: `New SQL`
   - Amount: from the table above (currency KES)
   - Deal owner: the contact owner
   - Close date: 60 days from now (default; adjust once cycle length is known; `icp.md` lists the buying cycle as Not found)
   - Associate with the contact and the company.
3. **Create task** "Book discovery call: {company}". Due: 1 business day. Assigned to the deal owner. Priority High.
4. **Send internal notification** to the deal owner: "Deal created for {company}. Stage: New SQL."
5. **Delay** 2 business days.
6. **If/then branch**: deal stage is still `New SQL`.
   - Yes: **Create task** for the owner "Deal has not moved in 2 days: {company}" and **send internal notification** to the sales manager `{{SALES_MANAGER}}`.
   - No: end.

## 5. Reports

HubSpot > **Reporting > Reports > Create custom report**. Save all three to a dashboard named `AURA Kenya Inbound`.

| # | Report | Build | What it tells you |
|---|---|---|---|
| 1 | **Funnel volume** | Data source: **Contacts**. Type: **Funnel** or **Single object** report. Funnel stages: `Lead`, `Marketing qualified lead`, `Sales qualified lead`, `Opportunity`, `Customer`. Filter: Create date is in the last 30 days; **Original source** or form submission is the demo form. Show counts and the conversion rate between stages. | How many demo requests become MQL, SQL and deals, and where they drop. |
| 2 | **ICP fit breakdown** | Data source: **Contacts**. Chart: **Donut** or **Bar**. Group by `ICP fit`. Filter: Create date is in the last 30 days. Add a second table report grouped by `ICP reason` (top 10) to see why people fail. | Share of requests that meet, miss or need review. Shows whether the website attracts the wrong audience. |
| 3 | **Pipeline value in KES** | Data source: **Deals**. Chart: **Bar**. Axis: **Deal stage**. Value: **Sum of Amount** (currency KES). Filter: Pipeline is `AURA Kenya Inbound`; deal stage is not `Closed Lost`. Add a second measure: **Sum of weighted amount** (HubSpot's "Weighted amount" property). | Open pipeline value by stage and the probability-weighted total. |

Check: the pipeline report shows KES, not another currency. The amounts reflect the placeholder values until you replace them.

## 6. Build order and test

| Step | Where | Task | Done when |
|---|---|---|---|
| 1 | HubSpot | Set currency to KES (2.1) | Test deal shows KES |
| 2 | HubSpot | Create `icp_fit` and `icp_reason` (2.2) | Both properties exist; internal values noted |
| 3 | HubSpot | Create the pipeline (2.3) | 6 stages in order |
| 4 | HubSpot | Create the active list (2.4) | Test contact appears in it |
| 5 | Clay | Create the table and webhook (3.1, 3.2) | A test payload arrives |
| 6 | Clay | Add helper columns, enrichment, `ICP Fit` and `ICP Reason` (3.3 to 3.5) | Tests A to D give the expected result |
| 7 | Clay | Connect HubSpot and add both write-back actions (3.6) | The test contact shows the right `icp_fit` and `icp_reason` |
| 8 | HubSpot | Build Workflow 1 (4.1). Leave it **off** | Reviewed |
| 9 | HubSpot | Build Workflow 2 (4.2). Leave it **off** | Reviewed |
| 10 | Both | Submit four test forms using your own address variants. Turn Workflow 1 on first, then Workflow 2 | Each test lands in the right branch; tasks and notifications arrive |
| 11 | HubSpot | Build the three reports (5) | Dashboard shows the test data |
| 12 | Both | Delete the test records | No test data in the live list |

**Do not turn either workflow on for real traffic until step 10 passes.**

## 7. Open decisions for the owner

1. Real deal values and probabilities (replace section 2.3).
2. Hard exclusion or `Needs review` for existing partners (section 3.5).
3. The people for `{{BD_OWNER_POOL}}`, `{{REVIEW_OWNER}}`, `{{PARTNER_LEAD}}` and `{{SALES_MANAGER}}`.
4. Whether the demo form already asks for company website and country.
5. Whether to send a decline or referral email for `Doesn't meet criteria` (needs approved copy).
6. Whether fleets and logistics need a size test beyond headcount (section 0, item 5).
