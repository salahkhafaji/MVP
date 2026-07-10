# Marketing Intelligence Platform — Technical Documentation

---

## 1. System Overview

### What the system does
The platform collects external and internal business signals, turns them into insight, turns insight into decisions, turns decisions into automated actions, and measures the results of those actions — then feeds the results back in as new data.

### Core architecture principle
Every phase is built from the same 7 recurring technical building blocks. Only the *data source* and *intelligence level* change per phase — the underlying system shape stays consistent:

1. **Data ingestion** — pulling data from APIs, forms, or scrapers
2. **Storage** — saving raw and processed data
3. **Processing/AI layer** — turning raw data into insight
4. **Orchestration/scheduling** — running jobs automatically
5. **Automation/execution** — triggering real-world actions
6. **Frontend/dashboard** — displaying data to humans
7. **Notifications** — alerting on important events

### High-level data flow
```
External APIs / Manual input
        |
        v
[Phase 1: Intelligence Core] --raw signals--> storage
        |
        v
[Phase 2: Measurement Dashboard] --visualizes--> storage
        |
        v
[Phase 3: Business Knowledge] --context--> storage
        |
        v
[Phase 4: Decision/Strategy Engine] --recommendations--> 
        |
        v
[Phase 5: Execution Engine] --real actions--> WhatsApp / Email / CRM
        |
        v
[Phase 6: AI Science Layer] --analyzes results--> feeds back into Phase 4
```

### Deployment approach
- **Local machine first** — for building and demoing (fastest iteration, zero cost)
- **Cheap hosting later** — Railway or Render (free/low tier) once ready for always-on monitoring
- Code should not hardcode "runs locally" assumptions, so moving to hosting later is a config change, not a rewrite

### Repository & secrets
- GitHub for version control from day one
- `.gitignore` configured from the first commit so API keys/secrets are never committed
- Environment variables (`.env` file, not committed) for all API keys

### Security/access note (deferred by design)
Authentication and role-based access are intentionally not part of the early phases (per project decision). The database schema will avoid hardcoding single-user assumptions so login can be added later without a rebuild.

---

## 2. Phase 1 — Intelligence Core

### Goal
Prove the concept using only free data sources — no paid tools required.

### Tech stack
| Component | Tool |
|---|---|
| Language/framework | Python + FastAPI |
| Trends data | `pytrends` (Google Trends wrapper, no API key) |
| News/brand monitoring | NewsAPI.org or GNews (free tier, keyword search) |
| Scheduler | APScheduler (in-process, no external dependency) |
| Storage | SQLite |
| Dashboard | Streamlit |
| Notifications | Telegram Bot API |

### Contents / features
- Trends monitoring (keyword-based, pulled on a schedule)
- News monitoring (keyword search across news sources)
- Brand monitoring (reuses the News module, searching your own brand name as a keyword — no extra build needed)
- Push notifications via Telegram when something crosses a defined threshold
- Basic dashboard showing collected data

### Deferred from original scope
- Competitor monitoring and Platform Updates — need scraping or paid data sources, not realistic in a 1-week build; moved to a later iteration

### Time & cost
- Time: 5–7 days
- Cost: $0

### Dependencies
- None — this is the starting point

---

## 3. Phase 2 — Measurement & Dashboard Basics

### Goal
Make the collected data look valuable and presentable — this is what creates impact in an early demo, which is why it was moved up from its original position (5th) to 2nd.

### Tech stack
| Component | Tool |
|---|---|
| Charts | Plotly (or Altair) |
| Storage upgrade | Supabase (hosted Postgres, free tier) |

### Contents / features
- Proper KPI charts and visual reporting
- Historical data view (trend over time, not just latest snapshot)
- Forecast vs. Actual placeholder view (real forecasting logic comes in Phase 6)
- Migration from SQLite to Supabase Postgres to handle larger data volume

### Time & cost
- Time: 5–7 days
- Cost: $0–10/month (Supabase free tier likely sufficient at MVP scale)

### Dependencies
- Requires Phase 1's data collection to be running (something to visualize)

---

## 4. Phase 3 — Business Knowledge Layer

### Goal
Build the knowledge base manually before automating it, at no cost.

### Tech stack
| Component | Tool |
|---|---|
| Data entry UI | Streamlit forms |
| Storage | Postgres relational tables (same Supabase instance as Phase 2) |

### Contents / features
- Manual data entry for: business information, products, customers, market/competitor info
- Simple relational tables (not a graph database)

### Deferred from original scope
- "Knowledge Graph" (would need Neo4j) — postponed until there's enough data volume and real usage to justify it; overkill for an MVP

### Time & cost
- Time: 4–6 days
- Cost: $0

### Dependencies
- Requires Phase 2's storage layer (Supabase) to be in place

---

## 5. Phase 4 — Decision / Strategy Engine

### Goal
First phase where real recurring cost is introduced, in exchange for AI-generated insight.

### Tech stack
| Component | Tool |
|---|---|
| AI/LLM | OpenAI API or Anthropic API |
| Scoring logic | Python rule-based scoring (custom, not a library) |

### Contents / features
- AI-generated recommendations, using an LLM fed the data collected in Phases 1–3
- Opportunity scoring (rule-based)
- Automated SWOT generation
- Simple budget-allocation suggestions (full modeling comes later, in Phase 6)

### Time & cost
- Time: 7–10 days
- Cost: ~$20–50/month (LLM usage, pay-per-token — scales with how much data/how often you query)

### Dependencies
- Requires Phase 1 (signals) + Phase 3 (business context) as input data for the LLM prompts

---

## 6. Phase 5 — Execution Engine

### Goal
Turn insights into automatic actions instead of just reports.

### Tech stack
| Component | Tool |
|---|---|
| Automation/workflow | n8n (self-hosted via Docker) |
| Messaging | Twilio API (WhatsApp + SMS) |
| Email | SMTP or SendGrid free tier |
| CRM | HubSpot free tier, or a custom table if no CRM yet |

### Contents / features
- n8n workflows connecting the pieces (trigger → action)
- Email actions
- WhatsApp messaging actions
- CRM record updates

### Note (from earlier discussion)
Since real customer messaging starts here, this is the point to revisit data-privacy/consent requirements before going live with real contacts — not before.

### Time & cost
- Time: 7–10 days
- Cost: ~$25–60/month (Twilio WhatsApp Business API fees + small VPS for n8n, ~$5–10/month)

### Dependencies
- Requires Phase 4's recommendations as the trigger for actions

---

## 7. Phase 6 — AI Science Layer

### Goal
Most advanced phase — realistically requires real historical data from actual paying customers/usage before it can be done properly. Not part of the early MVP; included here for completeness of the full roadmap.

### Tech stack
| Component | Tool |
|---|---|
| Media mix modeling | Google Meridian (open-source, pure Python — easier to integrate than R-based alternatives like Robyn) |
| Forecasting | Prophet (simpler starting point before full MMM) |

### Contents / features
- Media Mix Modeling integration
- Predictive forecasting
- Budget optimizer
- Incrementality testing (measuring true causal impact of spend)

### Time & cost
- Time: 2–4 weeks minimum (research-grade work, not a quick build)
- Cost: mostly free compute; the real cost is **data** — MMM needs 1–2 years of historical ad-spend + revenue data, which likely isn't available until there are real paying customers generating that history

### Dependencies
- Requires Phase 5 to have been running long enough to generate real historical performance data to model against

---

## 8. Cross-phase summary table

| Phase | Time | Monthly cost | Key tech |
|---|---|---|---|
| 1. Intelligence Core | 5–7 days | $0 | pytrends, NewsAPI, SQLite, Streamlit, Telegram |
| 2. Measurement Dashboard | 5–7 days | $0–10 | Plotly, Supabase |
| 3. Business Knowledge | 4–6 days | $0 | Streamlit forms, Postgres |
| 4. Decision/Strategy | 7–10 days | $20–50 | OpenAI/Anthropic API |
| 5. Execution Engine | 7–10 days | $25–60 | n8n, Twilio, HubSpot |
| 6. AI Science Layer | 2–4 weeks | ~$0 (needs data, not budget) | Google Meridian, Prophet |

**Total to full product:** roughly 8–10 weeks solo, assuming no blockers, with real recurring cost starting at Phase 4.

---

*End of document.*
