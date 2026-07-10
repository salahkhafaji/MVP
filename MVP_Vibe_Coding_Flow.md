# MVP Build Plan — Vibe Coding + Existing Tools Approach

---

## Purpose of this document

This describes an alternative way to reach the same goal (see full flow working, fast, low cost) — but instead of writing every piece of code by hand, we lean on:
- **Vibe coding** — using an AI coding assistant (Claude Code, Cursor, etc.) to generate/wire code quickly instead of writing it line by line
- **Existing tools/services** — using ready-made platforms instead of building things from scratch, wherever a free option exists

This document does not contain code. It describes the blocks, what goes in each, which existing tool to use, and how vibe coding fits into building it.

---

## How many big blocks, and why

The full flow breaks down into **5 big blocks**. This matches the 5 phases from the earlier plan (Phase 6 / AI Science Layer is excluded — it needs real historical data that doesn't exist yet, so it can't be usefully "vibe coded" or faked).

```
Block 1: Collect --> Block 2: Store --> Block 3: Show --> Block 4: Decide --> Block 5: Act
```

Each block should work on its own before connecting to the next — that satisfies your requirement of "each block has good functionality" on its own, not just as part of a chain.

---

## Block 1 — Collect

**What it contains:** pulling one piece of external data (e.g. news about your brand or industry) automatically.

**Existing tool option (no/low code):**
- **n8n** (free, self-hosted, or their free cloud trial) — has a built-in RSS/News node and HTTP Request node. You can build "fetch news every hour" as a visual workflow with zero custom code.
- Alternative if you want to stay in code: NewsAPI.org free tier, called with a short script.

**How vibe coding helps here:** if you go the code route instead of n8n, you ask the AI assistant to write the small fetch script for you (a few lines), rather than writing/debugging API calls yourself.

**How to validate this block alone:** you should be able to trigger it and see raw data appear (in n8n's execution log, or printed/saved to a file) — before anything else exists.

**Cost:** $0

---

## Block 2 — Store

**What it contains:** saving what Block 1 collects somewhere queryable.

**Existing tool option:**
- **Supabase** (free tier) — gives you a hosted database with a visual table editor and auto-generated API, so you don't hand-write database setup code.
- n8n has a direct Supabase node, so Block 1 → Block 2 can be wired together visually with no code at all.

**How vibe coding helps here:** if you're not using n8n's built-in node, you ask the assistant to write the "save this to Supabase" snippet.

**How to validate this block alone:** open the Supabase table editor and see rows appearing after Block 1 runs.

**Cost:** $0 (free tier)

---

## Block 3 — Show

**What it contains:** a simple visual view of what's stored.

**Existing tool option:**
- **Supabase** itself has a basic built-in table/chart view — usable as-is for the thinnest MVP, zero build time.
- If you want something nicer: **Streamlit** (still very fast to stand up) or embedding a free **Looker Studio** / Google Sheets chart connected to Supabase.

**How vibe coding helps here:** ask the assistant to generate one small Streamlit page that reads the Supabase table and shows a chart — this is a well-known pattern, so the assistant can produce it in one shot.

**How to validate this block alone:** you should be able to look at this view and understand what Block 1 collected, without opening the database directly.

**Cost:** $0

---

## Block 4 — Decide

**What it contains:** turning the stored data into one AI-generated recommendation.

**Existing tool option:**
- **n8n's built-in AI/LLM node** (connects directly to OpenAI or Anthropic) — you can build "take this data + this prompt → get a recommendation" visually, no custom code needed.
- Or call the OpenAI/Anthropic API directly with a short prompt if not using n8n.

**How vibe coding helps here:** ask the assistant to help you word/structure the prompt well (this is actually where AI assistance is most valuable — prompt design, not plumbing code).

**How to validate this block alone:** trigger it manually with sample data and confirm you get a sensible recommendation back — before wiring it to real Block 1–3 data.

**Cost:** ~$1–5 total for testing (LLM calls are pay-per-use and cheap at low volume)

---

## Block 5 — Act

**What it contains:** doing something with the recommendation — the simplest possible action, not a full CRM/WhatsApp system yet.

**Existing tool option:**
- **n8n's Telegram or Email node** — send yourself the recommendation as a message. Fully visual, no code.
- This deliberately skips WhatsApp/CRM for now (those need paid accounts/approval and aren't needed to prove the flow).

**How vibe coding helps here:** minimal — this is usually just filling in a form field in n8n (which chat/email to send to), not something you'd need AI help writing.

**How to validate this block alone:** send a test message manually and confirm it arrives.

**Cost:** $0

---

## Putting it together

Once each block works alone, connect them in n8n as one workflow: Block 1 → Block 2 → Block 3 (viewed separately) → Block 4 → Block 5. Since most of this lives inside n8n as visual nodes, "connecting" mostly means dragging a line between nodes rather than writing integration code.

## Why this is fast

- 4 of 5 blocks can be built with **zero custom code** using n8n + Supabase's built-in nodes
- The only place an AI coding assistant is genuinely doing real work is Block 3 (if you want a nicer view than Supabase's default) and prompt-wording in Block 4
- Nothing here requires paid accounts except small, pay-as-you-go LLM usage

## Estimated total time

**1–2 days**, since most blocks are visual configuration rather than writing and debugging code.

## What's intentionally left out (and why)

- WhatsApp, CRM integration, real business-data forms, AI science/MMM — none of these are needed to prove the flow works, and adding them now would slow this down without adding proof value.

---

*End of document.*
