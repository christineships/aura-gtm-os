# Whiteboard: AURA Kenya GTM system, end to end

Status: draft for [INSERT SCREENSHOT 1: Whiteboard End-to-End System Diagram]. This is a Mermaid version. The Miro board "AURA GTM System" still shows the older outbound-only diagram (`diagrams/aura-gtm-system.svg`); it was not updated because the Miro connection needs sign-in in this session. Paste this into Miro or screenshot the rendered diagram from GitHub.

Colors: green = built and live-verified, amber = built but not run, grey dashed box = planned, not built. Every arrow is a solid, active flow; dashes are used only for the planned box.

```mermaid
flowchart TD
    CTX["GitHub Context OS<br/>icp.md, personas, signal matrix,<br/>workflow spec, work logs"]

    subgraph OUT["Outbound (Weeks 1 to 4)"]
        direction TB
        CO["Clay: Companies<br/>Kenya, Insurance + Banking + Financial Services<br/>11 to 10,000 employees<br/>IRA / CBK licence gate, partner hold"]
        PE["Clay: People (C-Suite)<br/>routing C1 to C12, work email waterfall<br/>fit_score: 85 / 35 / blank"]
        AU["Clay: Audience and Write to Audiences workflow<br/>Kenyan Banks and Insurers, Mid-Sized"]
        SEQ["Sequencer push<br/>Smartlead / Instantly + HeyReach<br/>built, never run"]
        CO --> PE --> AU
        PE --> SEQ
    end

    subgraph N8N["n8n Cloud: clay-to-sheet (Week 4)"]
        direction TB
        WH["Webhook POST clay-leads<br/>fed by Clay HTTP API column"]
        CL["Clean Fields<br/>trim, missing = empty"]
        SR["Set Route<br/>review / hot / other + reasons"]
        AP["Append to Leads"]
        RS{"Route Split"}
        H["Hot Lead"]
        O["Other Lead"]
        R["Needs Review"]
        WH --> CL --> SR --> AP --> RS
        RS -->|hot| H
        RS -->|other| O
        RS -->|review| R
    end

    GS[("Google Sheets<br/>AURA Kenya n8n Leads, tab Leads")]

    subgraph INB["Inbound demo requests (Week 3)"]
        direction TB
        FM["HubSpot form<br/>AURA Kenya Demo Request"]
        W1["Workflow 1: Demo request to MQL<br/>send webhook to Clay"]
        CI["Clay: Demo Form ICP Fit Check<br/>ICP Fit + ICP Reason"]
        DL["10-minute delay<br/>until ICP fit is known"]
        BR{"3-way branch on ICP fit"}
        MQL["Meets criteria<br/>MQL, owner, call task"]
        NR["Needs review<br/>review task"]
        UQ["None met<br/>Unqualified"]
        FM --> W1 --> CI
        W1 --> DL
        CI -->|"HubSpot: Update Object"| DL
        DL --> BR
        BR --> MQL
        BR --> NR
        BR --> UQ
    end

    FB["PLANNED / NEXT STEPS (not built)<br/>send via a sending tool, reply handling in n8n, 60-day re-queue,<br/>suppression sync, Friday feedback loop into the Context OS,<br/>HubSpot Workflow 2 and the three reports"]

    CTX --> CO
    PE -->|"one row per call"| WH
    AP --> GS
    CTX --> WH
    CTX --> FM
    FB ~~~ OUT

    classDef live fill:#d7f0dc,stroke:#2f7d3e,color:#111;
    classDef built fill:#fdf0c9,stroke:#b58a00,color:#111;
    classDef plan fill:#eceff1,stroke:#78909c,color:#111,stroke-dasharray: 4 3;
    class CTX,CO,PE,AU,WH,CL,SR,AP,RS,H,O,R,GS,FM,W1,CI,DL,BR,MQL,NR,UQ live;
    class SEQ built;
    class FB plan;
```

## Notes for the board

- Outbound and the n8n router share one hand-off: one Clay row, one HTTP API call, one webhook.
- Inbound and outbound do not share n8n. Inbound lives entirely in HubSpot and Clay.
- Owner-reported: the live n8n router, the Clay HTTP API column and the Sheet rows were checked by the owner in n8n Cloud, Clay and Google Sheets on 2026-12-04 (work-log/2026-W49.md).
