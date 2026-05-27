# ExportPay Triage — Product Requirements Document

**Project:** ExportPay Triage  
**Owner:** FinOps Support Team  
**Status:** In Development  
**Last Updated:** 2026-05-26

---

## 1. Problem Statement

Support agents handling export-pay Jira tickets spend significant time:
- Manually assessing ticket urgency without a consistent framework
- Reading between the lines to understand a requester's emotional state
- Drafting responses from scratch for each ticket, even when issues are recurring
- Triaging large backlogs without a clear view of which tickets need immediate attention

This results in inconsistent response quality, missed escalations, and slower resolution times.

---

## 2. Goal

Build an internal web tool that allows FinOps support agents to upload their daily Jira CSV export and instantly receive:
- A ranked, interactive dashboard of all outstanding tickets grouped by risk
- A structured priority and sentiment analysis per ticket
- A tailored, editable draft response ready to send — accessible from within the dashboard

---

## 3. Users

| User | Role | Usage |
|------|------|-------|
| Primary | FinOps support agent | Daily CSV upload + triage |
| Secondary | Team lead | Escalation oversight, high-risk review |

**Team size:** 2–5 agents  
**Access control:** Shared passphrase (`FinOps`) — no individual accounts required

---

## 4. Core Features

### 4.1 CSV Upload

- Single file input that accepts a Jira CSV export (standard Jira bulk export format)
- Analysis runs on three fields per ticket:
  - `Summary` — ticket title, used for keyword detection and display
  - `Description` — full ticket body, primary source for sentiment and priority analysis
  - `Custom field (Additional Info)` — requester's own summary; used when present
- If `Additional Info` is empty (27 of 93 tickets in the sample have no value), analysis falls back to `Description` alone and the ticket is flagged with an **Incomplete Info** badge
- Other CSV columns used for display and routing: `Issue key`, `Status`, `Priority`, `Reporter`, `Created`, `Assignee`
- Analysis runs entirely in the browser after upload — no data is sent to any external service

### 4.2 Dashboard Layout

**Tabs**

| Tab | Contents |
|-----|----------|
| All Tickets | All tickets from the CSV, grouped by risk swimlane |
| High Risk Only | Filtered view showing only High-risk tickets |

**Stats Bar** (shown above the swimlanes after upload)

Displays a summary strip:
```
93 tickets  |  12 High Risk  |  45 Medium  |  36 Low  |  Avg Sentiment: 6.2 / 10
```

**Swimlanes**

Three risk tiers, each collapsible:

| Tier | Color | Escalation Score |
|------|-------|-----------------|
| High Risk | Red | 7–10 |
| Medium Risk | Orange | 4–6 |
| Low Risk | Green | 0–3 |

Within each swimlane, tickets are sub-grouped by Jira status:

```
▼ HIGH RISK (12)
  ┌ Open (4)
  │  EP-1426  [URGENT] Wise Transfer Details   Shekhar Limbu   29 Apr   ●●●●●●●●●○  P1
  │  ...
  ├ In Progress (5)
  │  ...
  └ Support Pending (3)
     ...

▼ MEDIUM RISK (45)
  ┌ Open (...)
  └ ...

▼ LOW RISK (36)
  └ ...
```

Each ticket row shows:
- Issue key (e.g. EP-1426)
- Summary (truncated to ~60 chars)
- Reporter name
- Created date
- Risk score bar (visual)
- Priority badge (P1–P4)
- Jira Status badge
- **Incomplete Info** badge if Additional Info was empty
- Greyed out + "✓ Responded" label if agent has marked it done this session

### 4.3 Side Panel (Ticket Detail)

Clicking any ticket row opens a fixed right-side panel (~380px wide). The ticket list remains visible and interactive on the left.

**Panel header:**
- Ticket title (Summary)
- Issue key + link to open in Jira (`https://invisible.atlassian.net/browse/{issue-key}`)
- Close button (×)

**Panel body (scrollable), four sections:**

#### Ticket Metadata
| Field | Source |
|-------|--------|
| Reporter | `Reporter` column |
| Status | `Status` column |
| Created | `Created` column |
| Assignee | `Assignee` column |
| Issue Key | `Issue key` column |

#### Priority Card
Rule-based priority assessment:

| Signal | Source |
|--------|--------|
| AI inference | Keyword scoring reads context (financial impact, time sensitivity, compliance risk) |
| Keyword detection | Server-side scan: `urgent`, `asap`, `payroll`, `blocked`, `compliance`, `stuck`, `missing`, `not received`, `error`, `failed`, `escalat`, `immediate`, `critical`, `deadline` |
| Jira priority field | Extracted from `Priority` column if present |

**Output:** P1 Critical / P2 High / P3 Medium / P4 Low with color badge and one-sentence reasoning.

#### Sentiment Card
Scores across four dimensions (0–10 each):

| Dimension | Signals looked for |
|-----------|-------------------|
| Frustration | Venting, prior unresolved contact, repeated issue |
| Anxiety | Financial stress, personal impact, money stuck |
| Confusion | Doesn't understand what happened or next steps |
| Urgency | Time-sensitive signals, panic, immediate action |

Dominant emotion is highlighted with color. If Additional Info is missing, a note appears: *"Analysis based on Description only — Additional Info not provided."*

#### Escalation Risk Card
Composite 0–10 score:
- Color coding: 8–10 red, 5–7 orange, 0–4 green
- One-sentence risk summary
- Bulleted list of specific risk signals found (e.g., "Mentions payroll deadline", "Has contacted support previously")

### 4.4 Draft Generator

Located at the bottom of the side panel.

**Two tone variants** generated on-demand:

| Tone | When to use |
|------|-------------|
| **Empathetic** | High anxiety or frustration; requester is visibly distressed |
| **Professional** | Standard issue; no strong emotional signals |

Agent workflow:
- Click **"Generate Draft"** to produce both tone variants
- Switch between tones via tabs
- Edit draft directly in the textarea
- Click **"Regenerate"** for fresh variants
- Click **"Copy to Clipboard"** — shows "Copied!" feedback for 2 seconds

### 4.5 Mark as Responded

Each ticket row and the side panel both have a **"Mark as Responded"** button.
- On click: ticket row is greyed out and shows a "✓ Responded" label
- State is session-only — resets when a new CSV is uploaded
- Ticket remains visible in its risk group (not removed), so agents can still review it

---

## 5. Technical Architecture

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 14 (App Router), React 18, TypeScript |
| Styling | Tailwind CSS — light/neutral theme |
| Analysis | Rule-based engine (no LLM) — keyword scoring, word-list sentiment, pre-written templates |
| Deployment | Vercel (free tier) |
| Storage | None — fully stateless, no database |

### 5.1 API Routes

**`POST /api/auth`**
- Body: `{ passphrase: string }`
- Compares against `ACCESS_PASSPHRASE` env var
- Returns `{ ok: true }` or HTTP 401

**`POST /api/analyze-batch`**
- Body: `{ tickets: TicketRow[] }` where each `TicketRow` contains `{ summary, description, additionalInfo, issueKey, status, priority, reporter, created, assignee }`
- Runs fully local rule-based analysis for all tickets
- Returns `AnalysisResult[]` sorted by escalation score descending

**`POST /api/generate-draft`**
- Body: `{ ticketText: string, tone: 'empathetic' | 'professional' }`
- Returns a pre-written template draft selected by detected issue type and tone

### 5.2 Analysis Engine

- **Priority scoring:** keyword matching against tiered P1–P4 word lists applied to Summary + Description + Additional Info
- **Sentiment scoring:** word-list counters for Frustration, Anxiety, Confusion, Urgency
- **Escalation scoring:** composite of priority tier, prior-contact signals, ALL-CAPS markers, exclamation frequency, financial keywords
- **Risk tier mapping:** Escalation 7–10 → High, 4–6 → Medium, 0–3 → Low
- **Average sentiment:** mean of all per-ticket dominant sentiment scores, shown in stats bar
- **Response drafts:** pre-written templates selected by detected issue type and tone

### 5.3 CSV Parsing

- Client-side CSV parsing using `papaparse`
- Required columns: `Summary`, `Description`, `Custom field (Additional Info)`, `Issue key`, `Status`, `Priority`, `Reporter`, `Created`
- Graceful handling of missing optional columns
- Tickets with empty `Custom field (Additional Info)` are flagged `incompleteInfo: true`

### 5.4 Data Privacy

- Ticket text never leaves the server — no external API calls of any kind
- No logging, no analytics, no third-party services
- Nothing is persisted after the session ends

---

## 6. Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `ACCESS_PASSPHRASE` | No | Team passphrase (defaults to `FinOps`) |
| `JIRA_BASE_URL` | No | Defaults to `https://invisible.atlassian.net/browse` |

---

## 7. Non-Goals (v1)

- Jira API integration (planned for v2 — pull ticket by ID)
- Per-user accounts or login
- Ticket history / saved sessions across days
- Response template library
- Email or Slack integration
- Mobile-optimized layout (desktop-first)
- No LLM / AI API calls — fully self-contained, no external dependencies
- Persisting "responded" state across sessions or CSV re-uploads

---

## 8. Future Roadmap

### v2 — Jira Integration
- Connect to Jira via API token
- Pull tickets by project/filter — no CSV export needed
- Write draft back to Jira as a comment directly from the side panel

### v3 — Team Features
- Per-agent accounts
- Saved response templates ("good replies" bookmarked by agents)
- Team analytics: average escalation risk, sentiment trends over time

### v4 — Automation
- Auto-triage incoming tickets and notify agents of P1s
- Slack bot integration

---

## 9. Getting Started

```bash
# 1. Clone / navigate to project
cd /Users/winyme/export-pay-triage

# 2. Set up environment (no API key needed)
cp .env.example .env.local

# 3. Install and run
npm install
npm run dev

# 4. Open in browser
# http://localhost:3000
# Enter passphrase: FinOps

# 5. Export your Jira tickets as CSV (Jira → Issues → Export CSV)
# Upload the file on the dashboard page
```

---

## 10. Success Metrics

| Metric | Target |
|--------|--------|
| Time from CSV upload to ranked dashboard | < 5 seconds for 100+ tickets |
| Time to first draft response | < 10 seconds from clicking a ticket |
| Agent adoption | All 2–5 team members using daily within 2 weeks |
| Response consistency | Fewer escalations due to missed sentiment signals |
| Missed P1s | Zero undetected critical tickets |
