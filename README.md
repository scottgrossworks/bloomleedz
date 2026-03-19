# Project BloomLeedz — Sales Ontology Engine

**Code Name:** Project BloomLeedz
**Target Architecture:** Dell 7800 (Windows/Local-First) + Cloud Hybrid
**Created:** 2026-03-12
**Status:** Design Phase

---

## Executive Summary

Move from cold outreach to **contextual selling** by building a private "Sales Graph" of 300+ educational decision-makers in Los Angeles. Harvest digital footprints (X, Reddit, Facebook, School Boards) and store them in an Ontological Database (HydraDB). The system generates ultra-personalized emails that reference recent school events, personal interests, or specific pain points relevant to the **Bloomsights** product (student well-being/mental health).

---

## 0. Data Source — The Seed Database

**Live now.** 318 Client records in `bloomsights.sqlite`, accessible via `leedz-mcp`.

### Client Schema (Prisma)

```prisma
Client {
  id          String    @id @default(cuid())
  name        String
  email       String?   @unique
  phone       String?
  company     String?       // school name
  website     String?       // school website
  clientNotes String?       // free-text context
  createdAt   DateTime  @default(now())
  updatedAt   DateTime  @updatedAt
}
```

### What We Have (318 records)

| Field | Role in Pipeline |
|---|---|
| `name` | Principal / admin name — seed for social media searches |
| `email` | Direct outreach channel — also seed for LinkedIn lookup |
| `phone` | Secondary contact, low priority for enrichment |
| `company` | **School name** — key entity for board minutes, news scraping |
| `website` | School site — scrape for staff pages, mission statements, recent news |
| `clientNotes` | Any existing context — manual notes, prior interactions |

### Access

- **Tool:** `leedz-mcp` (connected, live)
- **DB:** `bloomsights.sqlite`
- **Current stats:** 318 clients, 1 booking, 1 config

### The Gap

The Client table is the **seed**. It tells us *who* and *where*. The ontology engine's job is to fill the gap — *what do they care about*, *what are they dealing with*, *what did they just post about*. That enrichment is what turns a cold list into a warm graph.

---

## 0.5 The Product — Bloomsights

**SEL (Social-Emotional Learning) space.** A tool for students to self-report their connectedness to other students and experiences. Creates visualizations and insights for administrators.

> **Note:** We are not debating the product's utility here. The product is what it is. The purpose of this project is to build the enrichment pipeline so that outreach is contextual, not cold.

---

## 0.6 Enrichment Schema — What We Want Per Client

The goal: turn each Client row into a **context card** rich enough to have a real conversation.

### Five Enrichment Layers

| Layer | What It Answers | Example Data | Sources |
|---|---|---|---|
| **School Profile** | What kind of school is this? | Title I, 1200 students, K-8, new principal 2025 | School website, CDE/NCES data |
| **District Pressure** | What mandates/priorities are coming down? | "LAUSD mandated SEL reporting for Title I" | Board minutes, district news, policy docs |
| **Personal Signal** | What has this person said publicly? | "Posted about student isolation on LinkedIn" | X, Reddit, LinkedIn, Facebook |
| **Timing** | What events create urgency? | Bond measure vote next month, grant deadline | Public records, local news |
| **Pain Point** | What structural problems exist? | 3 counselors for 1200 kids, high absenteeism | Staff pages, job postings, school report cards |

### Per-Client Context Card (Target Output)

```
CLIENT: Principal Maria Torres
SCHOOL: Jefferson Elementary (LAUSD)
PROFILE: Title I, 890 students, K-5, 68% free/reduced lunch
DISTRICT: LAUSD Board Resolution 2026-03: all Title I schools must
          report student connectedness metrics by Fall 2026
SIGNALS: LinkedIn post (Feb 2026) — "We need better tools to
         understand which students are falling through the cracks"
TIMING:  LCAP funding cycle opens April 2026
PAIN:    2 counselors for 890 students. Posted job listing for
         "Student Wellness Coordinator" (unfilled 4 months)
---
WARMTH SCORE: 8.5/10
ANGLE: The LAUSD mandate + her own LinkedIn post + the unfilled
       wellness role = she needs exactly this and knows it.
```

### What Makes This Different From Cold Email

Without enrichment: *"Hi, want to buy our SEL tool?"* → delete.

With enrichment: *"Hi Principal Torres, I saw LAUSD's new connectedness reporting requirement for Title I schools. With 890 students and your wellness coordinator role still open, Bloomsights might take some of that off your plate."* → reply.

The enrichment doesn't make the product better. It makes **you** better — you show up knowing their world.

---

## I. Stack Decisions

### Gemini's Original Suggestions vs. Our Choices

Gemini proposed OpenClaw, HydraDB, MiniMax, Docker. We're going leaner.

| Gemini Said | We're Doing | Why |
|---|---|---|
| OpenClaw orchestration | **FastAPI on Render** | Long-running enrichment jobs need a real server, not an agentic framework. FastAPI is Python-native — same language as scraping (BeautifulSoup, Scrapy) and LLM API calls. No context-switching. |
| HydraDB (ontology DB) | **Firebase Firestore** | We're storing context cards, not running graph traversals. Firestore is cheap, schemaless, real-time. If we need graph queries later, we add them — don't over-architect day one. |
| MiniMax for parsing | **Claude API** | One model family, one billing relationship. Claude handles parsing, drafting, and reasoning. No need for three different model vendors. |
| MiniMax M2.5 for graph reasoning | **Pinecone (reserve)** | Only if we need semantic search across board minutes or social posts. Not day-one. Hard facts in Firestore first. |
| Docker for local HydraDB | **No Docker** | Firebase is cloud-hosted. No containers to manage on the Dell. |
| Llama 3.2 local fallback | **Keep as option** | If PII processing needs to stay fully local, LM Studio + Llama is the fallback. But Firebase with security rules may be sufficient. |

### Chosen Stack

| Layer | Tool | Notes |
|---|---|---|
| **Seed Data** | `leedz-mcp` → `bloomsights.sqlite` | 318 clients, live now |
| **API / Backend** | Python FastAPI on **Render** | Long-running scraping + enrichment jobs |
| **Enrichment Store** | **Firebase Firestore** | Context cards per client, schemaless docs |
| **Compute (burst)** | **AWS Lambda** or **Modal** | Event-driven tasks: daily brief, email triggers |
| **LLM** | **Claude API** | Parsing, drafting, reasoning — one model |
| **Vector Search** | **Pinecone** (reserve, not day-one) | Only if semantic search proves necessary |
| **Frontend** | None (headless pipeline) | Output is context cards + drafted emails |

### What We're NOT Doing

- No Docker
- No OpenClaw
- No HydraDB
- No three-vendor model tier
- No mobile app
- No Vercel
- No Node.js
- No Celery

---

## II. The "Brain" — Model Selection

Single-vendor approach: **Claude API** for everything.

| Task | How Claude Handles It |
|---|---|
| **Parse scraped HTML** | Extract structured facts from raw school pages, board minutes |
| **Normalize social posts** | Turn messy social media text into clean fact statements |
| **Score warmth** | Given a context card, rate 1-10 and suggest the angle |
| **Draft outreach** | Write the personalized email using the context card |

If local PII processing is needed: **Llama 3.2 8B via LM Studio** on the Dell as fallback.

---

## III. The "Memory" — Firebase Firestore

### Why Not a Graph DB?

The enrichment schema (Section 0.6) is **five flat layers per client**, not a sprawling relationship graph. Each client gets one Firestore document:

```
/clients/{clientId}
  ├── seed: { name, email, phone, company, website, notes }
  ├── schoolProfile: { type, enrollment, grades, title1, frl_pct, ... }
  ├── districtPressure: [ { date, summary, source_url } ]
  ├── personalSignals: [ { platform, date, summary, url } ]
  ├── timing: [ { event, date, relevance } ]
  ├── painPoints: [ { summary, source } ]
  ├── warmthScore: 8.5
  ├── angle: "LAUSD mandate + LinkedIn post + unfilled role"
  └── lastEnriched: timestamp
```

If relationships between clients matter later (e.g., "these three principals are in the same district and all posted about the same issue"), we add Pinecone or a graph layer **then**. Not now.

---

## IV. Workflow: "The Night Shift"

1. **Ingestion** — FastAPI (Render) runs scraping jobs against school websites, CDE data, social platforms. Rotates through the 318-person list.
2. **Normalization** — Raw text sent to Claude API. Extracts structured facts per the five enrichment layers.
3. **Storage** — Facts written to Firestore under each client's document.
4. **Sales Intelligence** — Lambda/Modal runs the "Daily Brief" at 8:00 AM. Queries Firestore for top 5 warmest leads (by warmth score + recency of signals).
5. **Execution** — Claude API drafts personalized email for each top lead, using their full context card.
6. **Review** — Emails land in a draft queue (Gmail drafts via `gmail-sender` MCP). Human reviews and sends.

---

## V. Security Checklist

- **PII Protection:** Comptroller/private email data stays in local-only folder on Dell. Never sent to cloud APIs.
- **IP Rotation:** Proxy rotation for social media scraping to avoid home IP flagging
- **Firebase Security Rules:** Lock Firestore to authenticated service account only
- **Email Safety:** All outreach goes to draft queue, never auto-sent. Human in the loop.
- **Local Fallback:** Sensitive PII processing can route to Llama 3.2 on LM Studio if needed

---

## VI. Core Interaction Model — "Who Should I Email Today?"

### This Is Not a Program. It's a Conversation.

BloomLeedz is not a cron job or a pipeline you `python main.py`. The backbone is a **skill file** — an agent you talk to. You ask it a question, it queries the ontology, and it comes back with answers and reasons.

```
YOU:   "Who should I email today and why?"

AGENT: Here are your top 3 for today:

       1. Principal Maria Torres — Jefferson Elementary
          WHY NOW: LAUSD connectedness mandate drops in 6 months.
          She posted about student isolation 3 weeks ago. Wellness
          coordinator role still unfilled. LCAP funding opens April.
          ANGLE: Mandate pressure + personal concern + budget window.
          DRAFT: [ready to preview]

       2. Dr. James Park — St. Augustine Academy
          WHY NOW: Archdiocese SEL initiative announced last week.
          School has 1 counselor for 600 students. He retweeted a
          mental health awareness thread yesterday.
          ANGLE: Top-down mandate + understaffed + active on the topic.
          DRAFT: [ready to preview]

       3. ...

YOU:   "Show me the draft for Torres."
YOU:   "Make it shorter. Reference the LCAP funding specifically."
YOU:   "Good. Save to drafts."
```

### The Runtime Stack

```
YOU (conversation)
  ↓
Skill File (BloomLeedz agent logic — the "main()")
  ↓
OpenClaw (orchestration daemon on Dell 7800)
  ↓
LM Studio (local model — runs on your hardware)
  ↓
Ontology Store (enriched context cards — Firebase/local)
  ↓
Output: ranked leads + reasons + draft emails
```

### Why a Skill File, Not a Script

| Traditional Pipeline | Skill-Driven Agent |
|---|---|
| Runs on a schedule, dumps output | You ask when you're ready to sell |
| Batch processing, stale by morning | Real-time query against latest data |
| Fixed logic, fixed templates | Conversational — you refine the angle live |
| You read a report | You have a dialogue |

The skill file IS the main(). It holds the system prompt, the enrichment query logic, the scoring criteria, and the output format. OpenClaw keeps the data fresh in the background. LM Studio runs the local model. But the **decision** — who to email, what to say, whether to send — is always yours, in conversation.

### What the Skill File Needs to Know

1. **How to query the ontology** — pull a client's full context card
2. **How to score warmth** — weigh recency of signals, strength of pain points, timing of external events
3. **How to rank** — surface the top N leads with reasons
4. **How to draft** — generate a personalized email from the context card
5. **How to listen** — take your feedback ("shorter", "mention the grant", "skip this one") and iterate

### Background: OpenClaw Keeps the Data Fresh

OpenClaw runs as a daemon on the Dell. It handles the "Night Shift" — scraping, normalizing, storing enrichment data. You don't interact with it directly. It just keeps the ontology up to date so that when you ask "who should I email today," the answers are current.

```
OpenClaw Daemon (background, always running)
  ├── Scraping loop: school sites, board minutes, social platforms
  ├── Normalization: raw text → structured facts (via LM Studio)
  ├── Storage: enriched context cards → Firebase/local store
  └── Scheduling: rotates through 318 clients on a configurable cycle
```

### Local-First: LM Studio + Your Hardware

The LLM that powers the agent runs locally on your Dell 7800 via LM Studio. No cloud API calls for the core reasoning loop. Cloud APIs (Claude, etc.) are optional for specific tasks (drafting polished emails, parsing complex documents) but the ontology queries and warmth scoring run on your machine.

Model selection TBD — needs to fit Dell 7800 specs. Candidates:
- Llama 3.2 8B (fits easily, good for structured extraction)
- Mistral 7B (strong at following instructions)
- Phi-3 Medium (14B, if your RAM allows)
- Whatever runs well on your hardware — we test and pick

---

## Open Questions / Next Steps

- [x] ~~Define the initial 300-person target list schema~~ — **DONE: 318 clients in bloomsights.sqlite via leedz-mcp**
- [ ] Firebase project setup + Firestore schema
- [ ] FastAPI scaffold on Render (scraping endpoints)
- [ ] Claude API key provisioning for enrichment pipeline
- [ ] First enrichment pass: school profile layer (CDE/NCES data for 318 schools)
- [ ] Scraping skill development (school websites, board minutes)
- [ ] Social media scraping strategy (X, Reddit, LinkedIn)
- [ ] Email template framework for Bloomsights outreach
- [ ] Daily Brief agent logic and warmth scoring criteria
- [ ] Proxy/IP rotation strategy
- [ ] Pinecone evaluation (defer unless semantic search needed)



Technical Dossier: Project BloomLeedzObjective: A semi-automated lead-generation pipeline that parses local school administration data (318 records) to identify "Sales Catalysts" (e.g., leadership churn, budget approvals).1. The StackHost: Windows 11 with WSL2 (Ubuntu).Orchestrator: OpenClaw (Gateway port 18789).Engine (Local): LM Studio (v1 API at http://192.168.1.172:1234/v1).Model: Gemma 3 1B (Selected for 1.4s latency over larger 9B models).Database: Local SQLite/Prisma DB managed by a custom MCP server.Bridge: mcporter (connecting OpenClaw to the stdio MCP server).2. File Architecture & ConfigurationAll configurations live in the WSL filesystem, accessible via \\wsl$\Ubuntu\home\scottgrossworks\.A. OpenClaw Core (~/.openclaw/openclaw.json)The configuration uses a custom provider pointing to LM Studio.Critical Setting: "api": "openai-responses" (essential for the /v1/chat/completions endpoint).Parameters: Temperature set to 0.2; maxTokens capped to 200-400 to enforce brevity and prevent "chatty" personas.B. The "Agent Brain" (~/.openclaw/workspace/)Modular Markdown files define the agent's logic without verbose prose:IDENTITY.md: Defined as a Data Extraction Engine. Role is to find "Buckets of Water" (leads) and ignore conversational filler.USER.md: Contains the "Workflow Contract." Uses few-shot examples (Input/Output) to enforce pipe-delimited data extraction.TOOLS.md: Manual for the leedz-crm functions.SOUL.md: Currently blank to reduce token overhead and latency.C. The MCP Bridge (~/.mcporter/mcporter.json)The bridge calls a Windows-side Node.js process from WSL:Command: nodeArguments: ["/mnt/c/Users/Scott/Desktop/WKG/INVOICER/server/mcp/mcp_server.js"]3. Current System StateConnectivity: The bridge is Green. Running mcporter list leedz-crm successfully returns two tool definitions:the_leedz(message: string): A natural language router for CRM tasks.share_leed(...): A high-parameter tool to push leads to an AWS/DynamoDB marketplace.Performance: Latency is optimized at ~1.4s per request using Gemma 1B.Limitation: The current MCP server exports only two top-level functions. The internal CRUD logic (Create Client, Get Stats) is currently "trapped" inside the the_leedz router.4. Immediate Implementation RequirementsA successor LLM should proceed with the following steps:Explode the MCP Tools: Modify mcp_server.js to explicitly export individual CRUD operations (e.g., get_school_records, update_lead_status) with JSDoc comments so mcporter can expose them as distinct tools.Refine Tool Binding: Update TOOLS.md to reflect the new, granular functions.Automate the Loop: Implement a recursive logic in USER.md or a script that pulls record $N$, evaluates for catalysts, and if "HOT," calls share_leed to push to the marketplace.Lead Persistence: Configure the agent to write "HOT" lead summaries to a local LEADS.md file in the workspace for human review.5. Interaction ProtocolNo Preamble: The user values economy of language and technical accuracy.Format: Pipe-delimited strings for data; concise bullet points for technical updates.Goal: Move from a "Chatbot" to a "Headless Processing Pipeline."
