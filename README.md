# AI Support Copilot — Grounded Reply Drafting for Human Agents

> An AI copilot that drafts a ready-to-send reply for every support ticket — grounded in the knowledge base and live account data — while a human agent reviews, edits, and sends.

**[▶ Live demo](https://copilot.bro9.vip)**  ·  Built on **Agno** agents + hybrid RAG  ·  *All data in the demo is 100% synthetic.*

<p align="center">
  <img src="assets/copilot.png" alt="Two-column agent workspace: ticket and context on the left, streamed suggested reply on the right" width="900">
</p>

---

## The problem

Support agents at a domain registrar (or any technical product) answer the same classes of tickets all day — transfer / EPP auth codes, DNS and nameserver changes, SSL issuance, renewals, domain redemption, WHOIS verification. Getting each reply right means checking the account, the domain's status, the eligibility rules, and the internal SOP — *then* writing a correct, on-brand response. It's slow, and quality varies from agent to agent.

This copilot does the lookup-and-draft work up front: for every ticket it retrieves the relevant knowledge, calls the account and domain tools, and streams a **suggested reply the agent can send as-is or tweak** — turning minutes of research into a quick review.

## What it does

- **One ticket → four structured cards, streamed live.** *Summary* (what the customer needs), *Agent notes* (internal reasoning and what to double-check), *Suggested reply* (customer-ready), and *References* (the exact KB sources used).
- **Grounded in real account data.** An Agno agent autonomously calls business tools (account lookup, domain status, transfer eligibility) and diagnostics (DNS / reachability / SSL / WHOIS), so the draft cites actual values instead of guessing.
- **Hybrid retrieval over the knowledge base.** SOP playbooks, help-center articles, and past resolved tickets are retrieved with **0.7 vector + 0.3 BM25** and grouped by source type before drafting — this is what keeps replies accurate and on-policy.
- **Human-in-the-loop by design.** The copilot never sends. Agents **Accept, Edit, or Reject** each draft; rejections capture a reason (should-escalate, inaccurate knowledge, missed context, stale data, tone, format), and every action is logged to improve future drafts.
- **Honest about its limits.** When a request needs a backend action or isn't documented, the draft says so in *Agent notes* and defers to a human instead of fabricating an answer.
- **English-first**, tuned for an international customer base.

## How it works

```mermaid
flowchart LR
    T[Support ticket] --> P[Parse + classify]
    P --> A[Agno agent]
    A <-->|tools| R["Hybrid retrieval<br/>(SOP · help center · past tickets)<br/>0.7 vector + 0.3 BM25"]
    A <-->|tools| B["Account & domain tools<br/>· DNS / SSL / WHOIS diagnostics"]
    A --> G[LLM drafts each section]
    G --> O["4 streamed cards:<br/>Summary · Notes · Reply · References"]
    O --> H{Human agent}
    H -->|accept / edit / reject| L[(Feedback log)]
```

The ticket is parsed, the agent retrieves the right knowledge and calls the tools it needs, then the LLM streams the four sections. A human agent reviews and acts on the draft; the feedback is stored to refine future output.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Agent / LLM | Agno agent framework, DeepSeek (OpenAI-compatible) |
| Retrieval | ChromaDB, bge-base-en-v1.5 embeddings, hybrid retrieval (0.7 vector + 0.3 BM25) |
| Tools | Account / domain business tools + DNS / SSL / WHOIS diagnostics (synthetic in the demo) |
| Backend | FastAPI, server-sent-events streaming, SQLite (ticket records + feedback) |
| Demo UI | React 18 + TypeScript + Vite (custom SSE parser, streamed cards) |

## About the demo

- **Synthetic data only** — a fictional registrar ("Acme Domains") with made-up customers, domains, orders, and a hand-written knowledge base. No real customer or business data.
- The agent's account and domain tools return **mock records matched to each sample ticket**, so drafts are grounded and reproducible without touching any real system.
- LLM calls are **rate-limited per IP** to keep the public demo cheap to run.
- **Source code is private** — this repository is a case study (write-up, architecture, screenshot). Happy to walk through the implementation on request.

**[▶ Live Demo](https://copilot.bro9.vip)**

## Who built this

Full-stack + AI engineer specializing in LLM agents, RAG, and human-in-the-loop copilots.

- Upwork: https://www.upwork.com/freelancers/~016600ee8394151c91
