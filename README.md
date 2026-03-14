# DAP — Delegated Agent Protocol

> A proposed open architectural pattern for peer-to-peer AI agent communication across opposing principals.

[![Status: Draft Concept](https://img.shields.io/badge/status-draft%20concept-blue)](#)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](#)
[![Contributions Welcome](https://img.shields.io/badge/contributions-welcome-brightgreen)](#contributing)

---

## The Problem

Today's AI assistants are **reactive and sessionless**. You open a chat, ask a question, and the session ends. The AI has no persistent mandate and no ability to act on your behalf between sessions.

Meanwhile, the organizations you deal with — ISPs, insurers, employers, healthcare providers — are rapidly deploying their own AI systems. These systems are optimized for the organization's goals, not yours.

The result: **an asymmetry**. Organizations field always-on, expert AI agents while individuals interact with general-purpose chatbots.

DAP is designed to close that gap.

---

## The Vision: Advocate AI

DAP is built around a class of AI called **Advocate AI** — narrow, domain-specialized agents that work persistently for a single principal and communicate peer-to-peer with counterpart agents.

| Your Agent | Counterpart Agent |
|---|---|
| 🏠 Home Network AI | ISP Network Support AI |
| 💼 Personal Job Hunt AI | Company Recruiting AI |
| 🏥 Medical Advocate AI | Hospital Billing AI |
| 🏠 Tenant Rights AI | Property Management AI |
| 💰 Personal Finance AI | Bank / IRS AI |
| 🚗 Auto Maintenance AI | Dealership Service AI |

Each pair shares a domain and potentially opposing interests. DAP defines how they communicate.

---

## What DAP Is (and Isn't)

**DAP is an architectural pattern** — not a product, not a library, not a company.

Think of it like REST or OAuth: a pattern that anyone can implement in their own domain, on their own stack, for their own use case.

### How it relates to MCP

Anthropic's [Model Context Protocol (MCP)](https://modelcontextprotocol.io) defines how a single agent connects to tools and data sources. DAP operates one layer up:

```
You ──── Your Advocate AI
              │  (MCP connects it to your data & tools)
              │
           [DAP]  ← peer-to-peer agent communication
              │
         Counterpart AI
              │  (MCP connects it to their data & tools)
         Organization
```

> **MCP = agent ↔ tools**  
> **DAP = agent ↔ agent**

DAP is designed to be MCP-compatible. An agent equipped via MCP can use DAP to communicate with a counterpart.

---

## Core Components

A DAP-compliant implementation addresses six layers:

### 1. Identity & Delegated Authority
Each agent carries a verifiable credential: who it represents, what it's authorized to do, and the limits of its mandate.

```
"This agent represents [user], authorized to negotiate
service restoration for account #XXXX. It may accept
remedies up to $50 credit without human escalation."
```

### 2. Session Establishment
A trust handshake before substantive exchange — mutual identity verification, domain compatibility check, and intent declaration.

### 3. Domain Vocabulary
DAP defines a standard message envelope. Domain-specific schemas (networking, employment, healthcare, etc.) define the content. Verticals diverge; the envelope stays standard.

### 4. Negotiation Primitives

| Primitive | Description |
|---|---|
| `INTENT` | Open a session with a declared goal |
| `PROPOSE` | Offer a resolution or action |
| `COUNTER` | Respond with an alternative |
| `ACCEPT` | Agree — may trigger a binding action |
| `REJECT` | Decline with optional reason |
| `DEFER` | Pause for principal consultation |
| `ESCALATE` | Flag for human review |
| `CLOSE` | End session with outcome summary |

### 5. Audit Trail & Human Oversight
Every DAP exchange produces a human-readable log. All messages are timestamped and signed. Outcomes are surfaced to the user in plain language. This is not optional — it is a core design requirement.

### 6. Trust & Adversarial Dynamics
Unlike internal multi-agent systems, DAP explicitly acknowledges that the two agents may represent **opposing interests**. The protocol is designed for adversarial conditions, not assumed cooperation.

---

## Open Questions

DAP is in early formation. These questions are open:

- Should DAP be a single universal protocol or a family of domain-specific protocols sharing a common envelope?
- How should delegation credentials be issued and verified? Existing PKI? Decentralized identity (W3C DID)?
- What governance body, if any, should steward DAP standards across verticals?
- How should DAP handle information asymmetry between agents?
- What liability framework applies when a DAP exchange results in a disputed agreement?
- Should DAP define mandatory human-approval thresholds, or leave this to implementation?

---

## Status

This is a **draft concept paper**, published to invite discussion.

There is no implementation yet. The goal of this repo at this stage is to:
1. Establish a canonical home for the idea
2. Invite critique, challenge, and refinement
3. Find collaborators interested in building toward a spec

---

## Contributing

This project needs people who will **push back, not just validate**.

Ways to contribute right now:
- **Open an issue** — challenge an assumption, identify a gap, propose an alternative
- **Start a discussion** — use GitHub Discussions for broader architectural conversations
- **Write a domain schema** — draft what DAP messages would look like in your field (networking, healthcare, employment, etc.)
- **Build a prototype** — a minimal two-agent DAP handshake in any language or framework

If you're interested in co-authoring a formal spec, open an issue and introduce yourself.

---

## Naming Note

*Delegated Agent Protocol (DAP)* is a working title. Alternatives under consideration:

- **AAP** — Agent Advocacy Protocol
- **ANP** — Agent Negotiation Protocol
- **PAP** — Personal Agent Protocol
- **CAP** — Counterpart Agent Protocol

Community input on naming is welcome. The pattern matters more than what we call it.

---

## Read the Full Whitepaper

The full concept whitepaper is available in [`whitepaper.md`](./whitepaper.md).

---

## License

MIT — this pattern belongs to everyone.
