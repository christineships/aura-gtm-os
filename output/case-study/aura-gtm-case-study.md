# Ship Your GTM System: AURA Kenya

Status: DRAFT for the owner to edit and approve. Not published to Notion. Screenshots are placeholders. Figures marked "owner-reported" come from the owner's own reading of Clay, HubSpot, n8n and Google Sheets, not from files in this repo. Everything else cites a repo file.

I built a go-to-market system for AURA Kenya from nothing, in about three weeks of build time: a research base, an ICP, a signal matrix, an outbound workflow in Clay, an inbound path in HubSpot, and an n8n router that sorts leads into a Google Sheet. This is what I built, why I made each call, what broke, and what I would do next.

[INSERT SCREENSHOT 1: Whiteboard End-to-End System Diagram]

---

## 1. The company and the problem

AURA is a B2B emergency response platform, founded in 2017. It lets businesses build security, medical and roadside response into their own products, and it runs in South Africa, Kenya, the UK and the US. Kenya launched in 2021 with a Nairobi office, and AURA says it has more than 2,000 vetted responders there (source: `context/docs/facts.md`, `context/docs/research/company.md`).

AURA does not sell to individuals. A partner such as an insurer adds AURA to its own customer offer, under its own brand, and pays per user per month. That shapes the whole go-to-market problem: AURA does not need thousands of buyers, it needs a small number of the right companies, and the right person inside each one.

The need in Kenya is real. Kenya's national 922 line launched on 5 August 2026 and covers medical evacuation only, so security and roadside response sit outside it. Ambulance density is about 1 per 100,000 people against a WHO benchmark of 1 per 50,000 (source: `context/docs/facts.md`, `market.md`). The proof in Kenya is also real, but it is all inside existing partners: Old Mutual, SanlamAllianz, ICEA Lion, Uber, Glovo and Greenwheels. There is no Kenyan case study, no published price and no customer count anywhere I could find (source: `context/docs/facts.md`).

So the problem I set myself was narrow and practical: find the Kenyan insurers and banks that look like AURA's existing partners but are not yet partners, work out who to talk to, reach them with a message that is true, and make sure every lead ends up somewhere a human can act on it.

## 2. ICP and signals

**Who I target.** My ICP is Kenyan businesses with a base of customers, staff, drivers or riders who want to add emergency response under their own brand. I ranked three tiers by evidence, not size (source: `context/icp/icp.md`):

- **Tier 1A:** insurers and banks. Old Mutual and SanlamAllianz show the pattern: they launched motor rescue first, then extended into health and SME lines. That is the sister-division move I built the outbound system around.
- **Tier 1B:** mobility, logistics and delivery platforms (Uber, Glovo, Greenwheels).
- **Tier 2:** corporate employee wellness and lone-worker programmes.

I was honest in the ICP about what I could not source. No Kenyan bank is a named AURA customer, and Tier 2 has no named Kenyan logo, so those are labelled INFERRED.

**Who I write to.** Three personas, detailed in `context/icp/personas.md`: a champion (head of operations, claims, product or bancassurance), an economic buyer (CEO, MD, CFO) and an influencer (security, legal, technology).

**Which signal I built first.** I scored eight signals on four tests (clear buying reason, enough volume, data I can actually get, and a natural story to tell) and built the top one: Signal S1, sister-entity expansion at multi-line insurers and banks, 18 out of 20 (source: `context/icp/signal-matrix.md`). The idea is simple. If a group insurer already offers motor rescue and is promoting health or SME cover, it has the customers and the digital distribution to add AURA to the next line without me having to educate it from scratch. That is my reasoning, labelled INFERRED in the matrix.

I turned it into a full workflow spec with a 12-cell routing matrix (three "existing assistance provider" values times four "target division role" values) and a five-touch cadence over ten days: email, LinkedIn connection plus DM, email, DM, email (source: `output/campaigns/sister-entity-insurer-expansion/workflow-spec.md`). I wrote the copy from a facts file that lists the only claims I am allowed to make, and anything not on that list renders as a blank placeholder rather than a guess (source: `context/messaging/facts.md`).

## 3. The system

Everything starts in one GitHub repo, which I call the Context OS: the ICP, personas, signal matrix, positioning, approved facts, the workflow spec, the build guides, a work log for every week and a rules file (`CLAUDE.md`) that tells the AI what it may and may not do. Rules I set: cite a source for every company fact, never invent numbers, no em dashes, ask before sending or publishing. GitHub is the source of truth and Notion is a read-only mirror.

From there the system has three parts, shown in the diagram:

1. **Outbound in Clay.** A workbook with four tables: Exclusions, Licensed List, Companies and People. Companies go through free checks first (exclusions, IRA and CBK licence lists, partner hold), then paid enrichment once per company. People are extracted, routed to one of twelve cells, and given a work email. A deterministic `fit_score` column separates decision-makers from gatekeepers (see section 5).
2. **A router in n8n.** One workflow, eight nodes. A webhook takes one Clay row at a time, cleans it, decides `hot`, `other` or `review` with plain rules (no AI, no API key), appends the row to a Google Sheet, then ends in one of three visible nodes.
3. **Inbound in HubSpot and Clay.** A demo-request form, a Clay ICP check, and a HubSpot workflow that waits ten minutes and then branches three ways.

I kept the sending tools out on purpose. The spec names Smartlead or Instantly for email and HeyReach for LinkedIn, but none of them is documented as live, so I never claimed a reply loop that does not exist.

[INSERT SCREENSHOT 3: Clay Audience & Workflow Segment]

## 4. The build

### Week 1: research, ICP, signals, spec
Six research files from public sources, then the ICP, personas, signal matrix, a system architecture doc and the structure-approved workflow spec. I also reviewed my own work as a skeptical head of sales and fixed five cells I could not trace to research (source: `work-log/2026-W46.md`).

### Week 2: Clay outbound
I built the four-table workbook with Auto-run off (Manual), so nothing spent credits until I chose. The test funnel, from my work log (source: `work-log/2026-W47.md`):

| Stage | Count |
|---|---|
| Kenya insurance and banking companies in Clay's preview (51 to 5,000 employees) | 78 |
| Imported as a test batch | 25 |
| Ready after licence checks and partner hold | 7 |
| People found at Ready companies | 28 |
| Verified work emails, Ready to Send | 10 |

Cost: 6.7 Data Credits (7 rounded) and 57 Actions across the whole workbook, with Companies using 5.0 credits and People 1.7 (owner-reported from Clay Usage). I could not get a per-column split because my toolkit had no Clay session set up, and I say so in the log rather than guess. I also built a Clay audience, "Kenyan Banks & Insurers, Mid-Sized", and sent 10 company records to it through a published workflow. The sequencer push was built but never run.

### Week 3: HubSpot inbound
I built the inbound path for demo requests: custom `ICP fit` and `ICP reason` properties, KES as the default currency, a six-stage pipeline, a "needs review" segment and the demo-request form. Then the part that took the most care, `Workflow 1: Demo request -> MQL`, which I explain in section 5.

[INSERT SCREENSHOT 4: HubSpot Inbound Workflow & Pipeline]

### Week 4: n8n router
I wrote the workflow JSON by hand, because Node.js was not installed and the n8n-mcp tool could not start. I imported and published it in n8n Cloud myself. I never let anything change a live workflow directly: files go in the repo, I review, import and activate. I also kept URLs, Sheet IDs and credentials out of the repo (checked on 2026-12-04, source: `work-log/2026-W49.md`). The rules I set for n8n are in `n8n/CLAUDE.md` and the flow is drawn in `n8n/wireframe.md`.

The routing rule is deliberately boring:
- If `fit_score`, `email` or `company` is empty, the row goes to `review`. I never guess a score.
- Otherwise a score of 70 or more is `hot` and anything lower is `other`.
- Each route ends in its own node so all three branches are visible on the canvas.

The 70 line is a working rule I set, not something I tested against real outcomes.

[INSERT SCREENSHOT 5: n8n Published 8-Node Canvas]

## 5. What worked and what broke

### 5.1 My first filters missed real insurers
**What broke.** The first outbound filters missed some of the most credible Kenyan underwriters and multi-line groups: Heritage, AAR, APA, Old Mutual, SanlamAllianz, Britam and CIC (owner-reported). Three things were going wrong:
- The headcount band of 51 to 5,000 was too narrow. Credible licensed insurers sit below and above it.
- Location was effectively head-office thinking. Several large underwriters are headquartered elsewhere and run a Kenyan office. I had already allowed any Kenyan office on 2026-11-20, but the size band was still shutting companies out.
- Groups like Britam and CIC tag themselves `Financial Services` on LinkedIn, so my industry filter dropped them before any check could look at them.

**What I did.** On 2026-12-04 I widened the band to 11 to 10,000 employees across any active Kenyan office, and kept `Financial Services` alongside `Insurance` and `Banking`. I did not let the wider filter flood the table: the IRA and CBK licence check is still the gate, which is what keeps unverified fintechs from costing credits. I also refined how the system spots bancassurance and sister-division signals (source: `context/icp/icp.md`, `work-log/2026-W49.md`).

**Result (owner-reported).** My Ready institutions went from 9 to 10, and Heritage Insurance came in.

> [CHECK BEFORE SUBMITTING: my W47 log says 7 Ready companies and 10 verified contacts in the baseline run, not 9 Ready. The 9 to 10 figure comes from a later run that is not in the work log. Either add that run to the log or reword this line.]

I want to be clear about the limits here. I did not re-run the whole funnel, so the 78, 25, 7, 28, 10 numbers above are the original baseline on the old band, and I have no credit figure for the wider run.

### 5.2 Assistants were passing as decision-makers
**What broke.** In `People (C-Suite)`, Executive and Personal Assistants came through next to the C-suite. Of the 10 verified contacts, 8 were real C-suite or chief-of-staff level and 2 were assistants (owner-reported). Sending the same message to a gatekeeper is a waste of a touch.

**What I did.** I did not touch the working `Role` formulas from Week 2. I added a separate `fit_score` column with a fixed formula: 85 for verified C-suite or Directors, 35 for assistants, blank when the email or company is missing. n8n then sends the 85s to `hot` and the 35s to `other`, and anything blank to `review`. No AI, so it is cheap and I can explain every result.

### 5.3 Manual mode hid rows and made testing confusing
**What broke.** I run Clay in Manual mode to protect credits. That meant newly added companies sat on `Held` until the upstream website and AI columns had run on a filtered view. And rows with no email were hidden under my `Ready to Send` view, so I could not see the rows I needed to prove the `review` path.

**What I did.** I switched temporarily to the Default View to test the `review` path and left my saved filters alone. It is a small fix, but it is the kind of thing that wastes an afternoon if you do not realise the view is hiding your test row.

### 5.4 The `{{85}}` bug
**What broke.** I connected Clay to n8n with an `HTTP API` (POST) column. Clay's AI body helper wrapped each field pill in literal curly braces, so n8n received the text `"{{85}}"` instead of `"85"`. My router saw a score that was not a number and sent good C-suite leads to `review`.

**What I did.** I removed the extra `{{ }}` inside the quotes. After that, n8n answered `200 OK` and rows landed correctly in the Google Sheet `AURA Kenya n8n Leads`, tab `Leads`, on all three routes: `hot` (score 85), `other` (score 35) and `review` (missing email and score). The router did its job on the bad data, which is why I built a `review` branch: it caught my mistake instead of quietly guessing.

One more thing I handled: Clay removes empty values by default, so a blank cell is missing from the JSON entirely. My rules treat a missing key and an empty one the same.

[INSERT SCREENSHOT 2: Clay Companies & People (C-Suite) Table showing fit_score and HTTP API 200 OK]

[INSERT SCREENSHOT 6: Google Sheets AURA Kenya n8n Leads showing hot, other, and review routes + before/after {{ }} fix]

### 5.5 The HubSpot inbound workflow
This is the part I rebuilt once.

**First version (2026-11-28).** The workflow ran on form submission with two branches: qualify as an MQL, or mark Unqualified. I tested it with one qualifying and one non-qualifying contact and both behaved. But it had no Needs-review branch, no Clay call and no delay (source: `work-log/2026-W48.md`). The problem: HubSpot cannot decide who qualifies on its own. The ICP check needs company data from Clay, and that takes a moment to come back.

**Final version (2026-12-03).** The workflow now does this:
1. A form submission sends a webhook to Clay with the contact's record ID and email.
2. Clay enriches the company, sets `ICP Fit` and `ICP Reason`, and a `HubSpot: Update Object` step writes both back to the contact.
3. HubSpot waits up to 10 minutes, until `ICP fit` is known.
4. A three-way branch on `ICP fit`:
   - `Meets criteria`: Marketing Qualified Lead, an owner is assigned, and a call task is created, due in one business day.
   - `Needs review`: a review task.
   - `None met`: lead status set to Unqualified.

I also updated the Clay `ICP Fit` formula so it accepts ISO country codes (`KE`, `NG`, `GH`), and confirmed the write-back to HubSpot was green.

**Live tests (owner-reported):**

| Test company | Data | Clay | HubSpot |
|---|---|---|---|
| KCB Bank Group | 6,884 employees, `KE` | Doesn't meet criteria (above the 5,000 band) | Unqualified |
| AAR Insurance | 785 employees, Insurance, `KE` | Meets criteria | MQL, owner assigned, call task created |

A fair note: the KCB test passed because KCB is above the inbound 5,000 limit. That is a good test of the rule, but it is also a reminder that a large real bank would be turned away by the inbound path, while my outbound band now goes up to 10,000. I left the inbound rule as it was because I have not decided to change it.

What is not done: Workflow 2 (SQL to deal), the three HubSpot reports, deal values (unset, nothing researched), and the test records are still in HubSpot and need deleting before real traffic. The call task is due in one business day; my plan had said four business hours.

### What worked, in short
- Running free checks before paid ones, with Auto-run off, kept the whole test workbook to 6.7 Data Credits.
- A strict facts file meant I never invented a number in copy.
- Deterministic rules (`fit_score`, the router, the ICP check) are easy to test and easy to explain.
- Building a `review` branch into both n8n and HubSpot turned my own mistakes into visible rows, not silent errors.
- Logging every change in a weekly work log made this write-up possible.

### What did not happen
I have not sent a single message. No sequencer is connected, so there are no replies, no meetings and no deals from this system. I have not measured reply rate, meeting rate or cost per meeting, and I will not quote any. The system is built and verified to the point where leads are found, scored, sorted and recorded. It has not been proven to generate pipeline.

## 6. What I would do next

In the order I would do them:

1. **Fix the facts I left unclear.** Settle the open items in the facts file (network size, response-time framing, 922 line wording) and delete the HubSpot test records before any real traffic.
2. **Re-run the Clay funnel on the wider band** and record real counts and credits, so section 5.1 stops resting on a number I cannot show.
3. **Pick and connect one sending tool,** run a small controlled send of the approved five-touch sequence, and check deliverability first. Nothing goes out without my approval.
4. **Build the reply loop in n8n,** starting from my parked `aura-replies.json` draft: classify replies, suppress opt-outs everywhere, route wrong-person replies back to people-finding, and re-queue non-responders after 60 days. Add error handling too, since today a failed Sheets append would still return `200` to Clay.
5. **Close the loop into the Context OS.** A Friday job that writes reply and meeting data back into the ICP and signal files, so the system learns from what actually happens.
6. **Finish HubSpot:** Workflow 2, the three reports, and researched deal values per company size.
7. **Test the thresholds.** The `fit_score` cut-off of 70 and the 51 to 5,000 inbound limit are both my rules, not proven ones. I would check them against real outcomes before trusting them.

---

*Sources: `context/icp/icp.md`, `context/icp/signal-matrix.md`, `context/docs/facts.md`, `context/messaging/facts.md`, `output/campaigns/sister-entity-insurer-expansion/workflow-spec.md`, `output/inbound/aura-inbound-plan.md`, `n8n/CLAUDE.md`, `n8n/wireframe.md`, `work-log/2026-W46.md` to `2026-W49.md`.*
