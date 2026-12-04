# End-to-End Outbound GTM System: AURA Kenya

> Designed from `context/icp/icp.md`, `context/icp/personas.md`, `context/icp/signal-matrix.md`, and `context/docs/research/`. Modelled on the Reliance HMO end-to-end architecture and verified against the four GTM system pillars. Updated 2026-12-03 to match the live build (see "Live stack" below).

> **Miro board:** [AURA GTM System](https://miro.com/app/board/uXjVEL4OVIA=/) (editable flowchart of this system; source spec in `diagrams/aura-gtm-system.json`).

---

## Live stack (2026-12-03)

| Layer | Status | What exists |
|---|---|---|
| Context OS | Live | GitHub repo: `CLAUDE.md`, `.claude/skills/`, `context/`, `output/`, `work-log/`, `weekly-priorities/`. Notion is a read-only mirror. |
| Clay, outbound | Built and run on a test list | Workbook `V1 - AURA - Multi-Line Insurers & Bancassurance`: 4 tables (`Exclusions`, `Licensed List`, `Companies`, `People`), `C1` to `C12` routing, `e1l1` and `dm1` copy variables, `Write to Audiences` workflow. Funnel `78 -> 25 -> 7 -> 28 -> 10`. Usage: 6.7 Data Credits (7 rounded), 57 Actions. Sequencer push was built but not run. |
| Clay, outbound targeting update (2026-12-04, owner-reported) | Live in Clay | Filters widened to Kenya (any active office), `Insurance`, `Banking` and `Financial Services`, 11 to 10,000 employees. New deterministic `fit_score` column on `People (C-Suite)`: 85 verified C-suite or Director, 35 Executive or Personal Assistant, blank if email or company is missing. Details in `context/icp/icp.md`. |
| Clay, inbound | Live, Auto-run on | Table `Demo Form: ICP Fit Check` (columns below). |
| HubSpot | Live | `ICP fit` and `ICP reason` properties, `KES`, `AURA Kenya Inbound` pipeline, `Needs review: inbound ICP` segment, `AURA Kenya Demo Request` form, `Workflow 1: Demo request -> MQL`. |
| n8n | Live for the Week 4 scope (owner-reported 2026-12-04: Published in n8n Cloud, all three routes verified with live Clay rows) | `n8n/clay-to-sheet.json` (Week 4 scope: Clay `fit_score` rows to Google Sheet, routed `hot`, `other` or `review`; see `n8n/wireframe.md`). `n8n/aura-replies.json` (reply routing) is parked until a sending tool is live. `n8n-mcp` is configured in docs-only mode and needs Node.js to start. |

Tools named in the node tables below that are not in this list (Smartlead, Instantly, HeyReach, Apollo, Prospeo, LeadMagic, ZeroBounce, Expandi) are planned or illustrative. None is documented as live. Real funnel and usage figures are in `work-log/2026-W47.md`; this week's tracking is in `work-log/2026-W49.md`.

---

## Visual System Flow (Node-by-Node Architecture)

```text
[1A Context OS (GitHub / CLAUDE.md)]
        │
        ▼
[1B Buying Signals: S1 Sister-Entity, S2 Rider Safety, S3 Rescue.co Overlap, S4 New Leader]
        │
        ▼
[1C Find Companies: Clay + Apify / IRA & CBK Lists]
        │
        ▼
[1D Enrich Company: Clay + Crawl4AI / Website & App Check]
        │
        ▼
   <1E ICP Fit?> ── No ──► [Drop / Log Exclusion in Clay]
        │ Yes
        ▼
   <1F Segment?>
   ├── Tier 1A: Banks & Multi-Entity Insurers ──► [1G Sister-Entity / Bancassurance Track]
   ├── Tier 1B: Mobility, Logistics & Gig ──────► [1H Rider & Fleet Safety Track]
   └── Tier 2: Corporate Employee Wellness ─────► [1I Duty-of-Care Track]
        │
        ▼
   <1J Existing Assistance Provider? (from Site / Press / Rescue.co List)>
   ├── Names Rescue.co (Roadside-Only) ──────────► [2A Security + Unified API Consolidation Angle]
   ├── Has Motor/General Rescue Only (Insurer) ──► [2B Sister-Entity Cross-Sell Angle (Health/SME/Bank)]
   └── No Emergency Provider Mentioned ──────────► [2C First-Time White-Label Launch Angle (Post-922 Gap)]
        │
        ▼
[2D Find People: Clay "Find People" + Apollo / LinkedIn Sales Nav (Champion, Economic Buyer, Influencer)]
        │
        ▼
[2E Find & Verify Email: Clay Waterfall (Prospeo / Apollo / LeadMagic / ZeroBounce)]
        │
        ▼
   <2F Email Valid?> ── No ──► [Fallback: LinkedIn DM / Connection Sequence via HeyReach or Expandi]
        │ Yes
        ▼
   <2G Already Active in CRM (HubSpot)?> ── Yes ──► [Exclude / Suppress Duplicate Outreach]
        │ No
        ▼
[2H Personalise Opener: Claygent reads Signal + Angle + Personas -> writes 1-line hook]
        │
        ▼
[3A Multi-Channel Sequence: Smartlead / Instantly (Email) + HeyReach (LinkedIn), 3-4 touches over 10 days]
        │
        ▼
[3B Reply Handling: n8n + LLM Intent Classifier]
   ├── Interested / Demo Request ──────► [Create Deal in HubSpot + Slack Alert to AURA Kenya BD]
   ├── Future Budget / Renewal Date ───► [Create HubSpot Task 60 Days Prior + Re-queue at 1B]
   ├── Wrong Person / Referral ────────► [Route Back to 2D with Referred Contact Name]
   ├── Unsubscribe / Not Relevant ─────► [Global Suppression List in HubSpot + Smartlead + Clay]
   └── No Reply After Sequence ────────► [Cool-Down 60 Days -> Re-enter at 1B on Next Signal]
        │
        ▼
[3C CRM Pipeline (HubSpot): Meeting Booked -> API/Staging Scoping -> Pilot Proposal -> Live Partner]
        │
        ▼
[3D Weekly Feedback Loop (Friday Review -> Updates 1A Context OS & current work-log, e.g. work-log/2026-W49.md)]
```

---

## Step-by-Step Specification (Tools, Actions & Decision Branches)

| Step | Stage Name | What Happens | Tool(s) | Decision & Where Each Answer Leads |
|---|---|---|---|---|
| **1A** | **Context OS** | Reads `CLAUDE.md`, `icp.md`, `personas.md`, `signal-matrix.md`, and `context/brand-kit/brand.md` to enforce Kenya ICP rules, compliance caveats (no guaranteed response times), and zero-em-dash style. | **GitHub + Claude Code / VS Code (`CLAUDE.md`)** | Feeds approved segments, persona titles, and message angles into **1B** and **2H**. |
| **1B** | **Buying Signals** | Always-on monitors detect priority triggers: **S1** (sister-entity expansion after motor rescue), **S2** (rider/fleet road safety pressure), **S3** (Rescue.co roadside-only overlap), **S4** (new Product/Claims/VAS/Ops/HR leader in 90-180 days), plus compound triggers **S7** (post-922 security/roadside gap) and **S8** (heavy rains). | **Crawl4AI (`tools/crawl4ai`), Apify, n8n (`n8n/`, drafted), Clay** | Detected signal + company domain passes to **1C** (or directly to **1D** if account is already known). |
| **1C** | **Find Companies** | Pulls net-new Kenyan lookalike accounts matching Tier 1A (IRA-licensed insurers, CBK-licensed banks), Tier 1B (delivery, ride-hailing, logistics, fleet apps), and Tier 2 (mid-to-large corporates). | **Clay ("Find Companies") + Apify / Kenyan Directories** | Raw company list passes to **1D** for firmographic and technographic enrichment. |
| **1D** | **Enrich Company** | Enriches Kenya headcount, urban presence (Nairobi/Mombasa/40+ towns), mobile app availability, existing rescue/roadside partners, and PSRA/compliance context. | **Clay Enrich + Crawl4AI (`tools/crawl4ai`)** | Enriched account record moves to decision gate **1E**. |
| **1E** | **ICP Fit Check** | Evaluates enriched company against `icp.md` criteria (enterprise/mid-to-large B2B2C base, urban coverage fit, non-SMB, non-D2C, non-unlicensed vendor). | **Clay Formula / AI Gate** | **Yes:** Proceed to **1F**. **No:** Drop and tag exclusion reason in Clay (`Not a Fit`). |
| **1F** | **Routing by Segment** | Routes qualified Kenyan accounts into their specific vertical track based on industry and user base type. | **Clay Router** | **Tier 1A (Banks & Insurers):** Route to **1G**. **Tier 1B (Mobility, Logistics & Gig):** Route to **1H**. **Tier 2 (Corporate Wellness):** Route to **1I**. |
| **1G-1I** | **Sub-Segment Track** | Assigns segment-specific proof points: **1G** (Old Mutual/SanlamAllianz proof, bancassurance/sister-entity bundling), **1H** (Glovo/Uber proof, live GPS rider tracking), **1I** (duty-of-care & PSRA-vetted staff safety). | **Clay** | All three tracks proceed to provider check **1J**. |
| **1J** | **Current Provider Check** | Checks scraped site/press data for existing emergency or roadside partners (such as Rescue.co or internal motor rescue). | **Clay + Crawl4AI** | **Names Rescue.co (roadside-only):** Route to **2A** (Security + unified API consolidation angle). **Has motor rescue only:** Route to **2B** (Sister-entity cross-sell to health/SME/banking). **No provider mentioned:** Route to **2C** (First-time white-label launch angle beyond 922 medical-only scope). |
| **2D** | **Find People** | Identifies 2 to 3 buying-committee contacts per account from `personas.md`: **Champion** (Head of Product, Claims, Care, VAS, Ops, or HR), **Economic Buyer** (CFO, CEO/MD, COO, CHRO), and **Influencer** (Chief Innovation Officer, Head of Legal, CTO, CRO). | **Clay ("Find People") + Apollo / LinkedIn Sales Navigator** | Matched contacts with LinkedIn URLs and titles move to **2E**. |
| **2E** | **Find & Verify Emails** | Runs multi-provider email enrichment and SMTP verification waterfall for each matched contact. | **Clay Waterfall (Prospeo, Apollo, LeadMagic, ZeroBounce)** | Passes verification status to decision gate **2F**. |
| **2F** | **Email Valid Check** | Checks whether a verified, deliverable corporate email was found. | **Clay Conditional Gate** | **Yes:** Proceed to CRM deduplication check **2G**. **No:** Route contact to **LinkedIn-only DM sequence** (skipping email in **3A**). |
| **2G** | **CRM Deduplication Check** | Queries CRM to check if the account or contact is already an active AURA partner (e.g., Old Mutual, SanlamAllianz, ICEA Lion, Uber, Glovo, Greenwheels), open deal, or suppressed contact. | **HubSpot CRM Lookup via Clay** | **Yes (Already in CRM/Active):** Exclude/suppress to prevent channel conflict. **No (Net-New / Unserved Sister Entity):** Proceed to **2H**. |
| **2H** | **Personalise Opener** | AI agent reads the exact signal (**1B**), angle (**2A/2B/2C**), and persona role (**2D**) to generate a concise, compliant opening line (no unverified ROI claims or guaranteed response times). | **Claygent (LLM Enrichment in Clay)** | Populates custom fields (`opener`, `signal_ref`, `angle_tag`) and pushes lead to **3A**. |
| **3A** | **Outbound Sequence** | Executes coordinated 3-to-4-touch sequence over 10 business days tailored by persona (Champion = operational visibility & claims audit trail; CFO/MD = predictable per-user economics; Legal/CTO = PSRA compliance & API ease). | **Smartlead / Instantly (Email) + HeyReach (LinkedIn)** | Sends outreach and streams all replies/bounces to **3B**. |
| **3B** | **Reply Handling** | Automatically classifies reply intent and triggers the exact next action without manual triage lag. | **n8n (`n8n/aura-replies.json`, drafted, not tested) + Slack**. The built draft uses a keyword classifier, not an LLM. | **Interested:** Create deal in HubSpot (**3C**) + instant Slack alert to Kenya BD. **Future Renewal/Budget:** Create HubSpot task 60 days prior + re-queue at **1B**. **Wrong Person:** Extract referred name and loop back to **2D**. **Unsubscribe:** Suppress across HubSpot, Smartlead, and Clay. **No Reply:** 60-day cool-down, then re-enter **1B** on next signal. |
| **3C** | **CRM Pipeline** | Planned enterprise stages (not live; the live inbound pipeline is in the next section). Tracks enterprise B2B2C deal progression: `Meeting Booked` -> `Discovery & Use-Case Scoping` -> `Aura Panic API / Staging Sandbox Review` -> `Commercial & Legal Sign-Off` -> `Live Partner`. | **HubSpot CRM** | Logs win/loss reasons, actual deal cycle length, and persona engagement for **3D**. |
| **3D** | **Weekly Feedback Loop** | Every Friday, exports reply rates, meeting rates, objection patterns, and win/loss data by signal (`S1-S8`), segment (`Tier 1A/1B/2`), and persona (`Champion/EB/Influencer`) back into the Context OS. | **n8n + Google Sheets / Notion + GitHub (the current week's `work-log/`, for example `work-log/2026-W49.md`; `icp.md`, `personas.md`, `signal-matrix.md`)** | Updates signal weights, adds real Kenyan buyer quotes to `personas.md`, resolves Open Questions in `icp.md`, and updates **1A Context OS** for Monday's run. Not built yet. |

---

## Inbound Demo Request Path (HubSpot, live)

> Built and verified live (owner-reported; see `work-log/2026-W48.md`). Plan: `output/inbound/aura-inbound-plan.md`. This path runs alongside the outbound system above. Outbound replies that book a demo (node **3B**) and website demo requests both end up in HubSpot.

### What is live

| Component | Live setup |
|---|---|
| Contact properties | `ICP fit` (dropdown: `Meets criteria`, `Doesn't meet criteria`, `Needs review`) and `ICP reason` (text). |
| Currency | `KES` (Kenyan Shilling) is the default currency. |
| Deal pipeline | `AURA Kenya Inbound`, 6 stages: `New SQL` 10%, `Discovery Scheduled` 25%, `Proposal Sent` 50%, `Negotiation` 75%, `Closed Won` 100%, `Closed Lost` 0%. Probabilities are defaults, not researched figures. |
| Segment | `Needs review: inbound ICP`, an active contact segment. |
| Form | `AURA Kenya Demo Request`, published. |
| Workflow | `Workflow 1: Demo request -> MQL` (contact-based). |
| Clay table | `Demo Form: ICP Fit Check`, Auto-run on. |

### Qualification gate: Clay table `Demo Form: ICP Fit Check`

Exact column headers, in order: `Webhook`, `Email`, `Hubspot Record ID`, `Company Domain`, `Enrich company`, `Name`, `Employee Count`, `Industry`, `Country`, `ICP Fit`, `ICP Reason`, `HubSpot: Update Object`.

- HubSpot sends `hs_object_id` and `email` to the table's webhook. Clay enriches the company, sets `ICP Fit` and `ICP Reason`, and `HubSpot: Update Object` writes both back to the contact (verified green).
- `ICP Fit` accepts ISO country codes (`KE`, `NG`, `GH`).
- The live tests are consistent with the plan's rule: Kenya, 51 to 5,000 employees. The outbound Clay filters were widened on 2026-12-04 to 11 to 10,000 employees; no change to the inbound `ICP Fit` rule has been reported, so it stays at 51 to 5,000 until the owner says otherwise. The exact `ICP Fit` formula is in Clay, not in this repo.

### Workflow 1: Demo request -> MQL

1. Trigger: contact submits the `AURA Kenya Demo Request` form and `Lifecycle stage = Lead`.
2. `Send a webhook` to Clay with the `hs_object_id` and `email` tokens.
3. `Delay` up to 10 minutes, until `ICP fit` is known.
4. 3-way branch on `ICP fit`:
   - `Meets criteria`: `Lifecycle stage = Marketing qualified lead`, owner assigned (`Christine Kariuki`), `Call` task due in 1 business day.
   - `Needs review`: review task.
   - `None met`: `Lead status = Unqualified`. Lifecycle stage stays `Lead`.

### Verified results (live tests)

| Test company | Data | Result |
|---|---|---|
| `KCB Bank Group` | 6,884 employees, `KE` | `Doesn't meet criteria` in Clay, `Unqualified` in HubSpot. |
| `AAR Insurance` | 785 employees, `Insurance`, `KE` | `Meets criteria`, `Marketing Qualified Lead`, owner assigned, call task created. |

### Not yet documented as built

- Workflow 2 (`SQL -> Deal`), the three reports, and the 4-business-hour call SLA from the plan. The live task is due in 1 business day.
- Deal values per size tier are still unset (the plan's KES figures are INFERRED placeholders; AURA publishes no price).
- Test records from the earlier checks may still be in HubSpot (plan step 12 says delete them before real traffic).
- Node **3C** above lists enterprise stages (`Meeting Booked` to `Live Partner`). The live inbound pipeline uses the 6 stages in the table, so the two are not yet reconciled.
- Existing-partner and broker handling from the plan (`Partner Match`, `Is Broker?`) is not among the live column headers. Owner to confirm whether `ICP Fit` covers it.

---

## Four-Pillar Architecture Audit (Slide 10 Checklist)

| Pillar | How AURA Kenya's GTM System Satisfies It |
|---|---|

---

## Visual Flowchart (GitHub Mermaid Diagram)

```mermaid
flowchart TD
    A[1A Context OS: GitHub & CLAUDE.md] --> B[1B Buying Signals: Multi-Line Insurers, Mobility Expansion, Rescue.co Overlap, New Leaders]
    B --> C[1C Find Companies: Clay + IRA/CBK Lists]
    C --> D[1D Enrich Company: Clay Use AI / Website & App Check]
    D --> E{1E ICP Fit?}
    E -- No --> E1[Drop & Log Exclusion e.g. Brokers / SMBs]
    E -- Yes --> F{1F Segment?}
    F -- Tier 1A: Composite Insurers & Banks --> G[1G Insurance & Bancassurance Track]
    F -- Tier 1B: Mobility & Logistics --> H[1H Rider & Fleet Safety Track]
    F -- Tier 2: Corporate Wellness --> I[1I Duty-of-Care Track]
    G & H & I --> J{1J Existing Provider?}
    J -- Rescue.co Roadside --> K1[2A Switch Rescue.co Client to AURA End-to-End Platform]
    J -- Internal Motor Only --> K2[2B Multi-Division Expansion Angle]
    J -- None Detected --> K3[2C First-Time White-Label Launch Beyond 922]
    K1 & K2 & K3 --> L[2D Find People: Champion, Economic Buyer & Influencer via Clay/Apollo]
    L --> M[2E Email Waterfall: Prospeo -> Apollo -> LeadMagic -> ZeroBounce]
    M --> N{2F Email Valid?}
    N -- No --> N1[LinkedIn-Only Sequence via HeyReach]
    N -- Yes --> O{2G Active in HubSpot CRM?}
    O -- Yes --> O1[Suppress / Exclude Duplicate]
    O -- No --> P[2H Claygent Personalised Opener]
    P --> Q[3A 4-Touch Multi-Channel Sequence over 10 Days]
    Q --> R{3B Reply Intent?}
    R -- Interested --> R1[HubSpot Deal + Slack Alert]
    R -- Future Budget --> R2[60-Day Task + Re-queue at 1B]
    R -- Wrong Person --> R3[Loop Back to 2D with Referral]
    R -- Unsubscribe --> R4[Global Suppression List]
    R -- No Reply --> R5[60-Day Cool-Down -> Re-enter 1B]
    R1 --> S[3C HubSpot Pipeline: Discovery -> API Sandbox -> Sign-Off -> Live]
    S --> T[3D Friday Weekly Feedback Loop -> Updates 1A Context OS]
```
