# DAP — Delegated Agent Protocol
### A proposed architectural pattern for peer-to-peer AI agent communication

**Draft v0.1 — Open for Community Discussion**

---

## Abstract

As AI agents become more capable and domain-specialized, a new class of interaction is emerging: AI agents acting persistently on behalf of individual users, negotiating and communicating with counterpart agents on the other side of real-world transactions.

This paper introduces the **Delegated Agent Protocol (DAP)** — a proposed open architectural pattern that defines how two agents, each representing a different principal, can communicate, negotiate, and resolve goals in a structured, auditable, and trust-aware way.

DAP is not a product. It is a pattern — analogous to REST or OAuth — intended to be implemented across verticals wherever two parties with potentially competing interests benefit from AI-to-AI communication.

---

## 1. The Problem

Today's AI assistants are reactive and sessionless. A user opens a chat, asks a question, and the session ends. The AI has no persistent mandate, no standing authority to act, and no ability to engage with the world on the user's behalf between sessions.

Meanwhile, the counterparties users interact with — ISPs, insurers, employers, healthcare providers — are rapidly deploying their own AI systems. These systems are optimized for the organization's goals, not the user's.

The result is an asymmetry: organizations field always-on, expert AI systems while individuals interact with general-purpose chatbots. DAP is designed to close that gap.

> *"You shouldn't need to know more about your insurance policy than the insurer's AI does. Your agent should."*

---

## 2. The Vision: Advocate AI

DAP is built around a new class of AI we call **Advocate AI** — narrow, domain-specialized agents that work persistently for a single principal (a person or organization) and are designed to interact peer-to-peer with counterpart agents.

**Key characteristics of an Advocate AI:**
- **Narrow domain expertise** — specialized in a single field (networking, employment, healthcare, etc.)
- **Persistent mandate** — continuously working toward a standing goal, not just responding to queries
- **Principal loyalty** — optimized for one user's interests, not a neutral or organizational perspective
- **Counterpart awareness** — designed to communicate with peer agents on the other side of a transaction
- **Human oversight** — surfaces decisions, agreements, and escalations to the user for review

**Examples of Advocate AI pairs:**

| Your Agent | Counterpart Agent |
|---|---|
| Home Network AI | ISP Network Support AI |
| Personal Job Hunt AI | Company Recruiting AI |
| Medical Advocate AI | Hospital Billing AI |
| Tenant Rights AI | Property Management AI |
| Personal Finance AI | Bank / IRS AI |
| Auto Maintenance AI | Dealership Service AI |

---

## 3. How DAP Relates to Existing Standards

### 3.1 Model Context Protocol (MCP)

Anthropic's Model Context Protocol (MCP) defines how a single AI agent connects to tools, data sources, and external services. It solves the problem of agent-to-resource communication.

DAP operates at a higher layer. Where MCP answers "how does an agent use a tool?", DAP answers "how do two agents talk to each other?"

```
MCP = agent ↔ tools
DAP = agent ↔ agent
```

MCP is the nervous system that equips each agent. DAP is the protocol governing how two equipped agents engage.

DAP is designed to be tool-agnostic and MCP-compatible. An agent that uses MCP to connect to its resources can use DAP to communicate with a counterpart agent that does the same.

### 3.2 Other Relevant Patterns

DAP draws inspiration from several existing standards while addressing a gap none of them fill:

| Standard | What it does / Where DAP differs |
|---|---|
| REST / HTTP | Defines resource-based communication between machines. DAP adds intent, authority, and negotiation semantics. |
| OAuth 2.0 | Defines delegated authorization between systems. DAP borrows the delegation model but extends it to agent-to-agent negotiation. |
| FIPA ACL | 1990s agent communication standard. Academically rich but pre-LLM and not designed for real-world adversarial dynamics. |
| OpenAI Agents SDK | Orchestration framework for multi-agent systems within one organization. DAP governs cross-organization, cross-principal scenarios. |
| Google A2A | Emerging agent interoperability protocol focused on task delegation across agent networks. DAP addresses the adversarial, cross-principal case that cooperative frameworks do not. |

---

## 4. DAP: Architectural Components

DAP is not a single specification but a layered architectural pattern. The following components define what any DAP-compliant implementation must address:

### 4.1 Identity & Delegated Authority

Each agent must carry a verifiable credential that establishes: who it represents, what it is authorized to do, and the scope and limits of its mandate.

- Signed delegation token issued by the principal
- Scope declaration: what the agent can propose, agree to, or must escalate
- Expiry and revocation support

> **Example:** *"This agent represents [user], authorized to negotiate service restoration for account #XXXX. It may accept remedies up to $50 credit without escalation."*

### 4.2 Session Establishment

Before substantive exchange, two agents must complete a trust handshake that establishes:
- Mutual identity verification
- Confirmation of domain compatibility (are both agents operating in the same vertical?)
- Declaration of intent: what goal is the initiating agent pursuing?
- Trust tier assignment: is the counterpart a verified organizational agent or unknown?

### 4.3 Domain Vocabulary

DAP defines a standard message envelope but relies on domain-specific vocabularies for content. Each vertical (networking, employment, healthcare, legal, etc.) defines its own schema for intents, entities, and resolution types.

This mirrors how financial systems use domain-specific protocols (FIX, SWIFT) while sharing common transport layers. DAP provides the envelope; domain working groups define the content schemas.

### 4.4 Negotiation Primitives

DAP defines a small set of universal message types:

| Primitive | Description |
|---|---|
| `INTENT` | Open a session with a declared goal and context |
| `PROPOSE` | Offer a resolution, action, or exchange |
| `COUNTER` | Respond with an alternative proposal |
| `ACCEPT` | Agree to a proposal — may trigger binding action |
| `REJECT` | Decline with optional reason |
| `DEFER` | Pause for principal consultation or more information |
| `ESCALATE` | Flag for human review on either or both sides |
| `CLOSE` | End the session with outcome summary |

### 4.5 Audit Trail & Human Oversight

Every DAP exchange must produce a human-readable audit log accessible to the principal. This is not optional — it is a core design requirement of the pattern.

- All messages timestamped and cryptographically signed
- Outcome summaries surfaced to the user in plain language
- Pre-defined thresholds for what requires explicit human approval before `ACCEPT`
- Full session replay available on demand

### 4.6 Trust & Adversarial Dynamics

Unlike internal multi-agent systems, DAP explicitly acknowledges that the two agents may represent **opposing interests**. The protocol must be designed for adversarial conditions, not assumed cooperation.

DAP implementations should support:
- **Counterpart verification** — is this agent who it claims to be?
- **Intent analysis** — is this agent behaving within expected parameters for its stated role?
- **Manipulation resistance** — can the counterpart agent trick your agent into agreements against your interest?
- **Trust scoring across sessions** — has this counterpart organization's agent behaved reliably in past exchanges?

---

## 5. Open Questions for the Community

DAP is a concept in early formation. The following questions are open and warrant community input:

- Should DAP be a single universal protocol, or a family of domain-specific protocols sharing a common envelope?
- How should identity and delegation credentials be issued and verified? Existing PKI? Blockchain? New infrastructure?
- What governance body, if any, should steward DAP standards across verticals?
- How does DAP handle situations where one side (typically the organizational agent) has significantly more information than the other?
- What liability framework applies when a DAP exchange results in an agreement the principal disputes?
- Should DAP define a mandatory human-approval threshold, or leave this to implementation?
- How should DAP interact with emerging AI identity standards (e.g., W3C DID, OpenID for AI)?

---

## 6. A Call to the Open Source Community

DAP is not owned by any organization. It is proposed here as a concept for the open source and standards community to evaluate, challenge, and build upon.

The authors believe that without an open standard in this space, the agent-to-agent communication layer will be captured by large platforms — creating a new form of asymmetry where only organizations with proprietary infrastructure can field effective agents.

An open DAP benefits everyone: individuals gain agents that can truly advocate for them; organizations gain a common protocol that reduces integration costs; and the broader AI ecosystem gains a trust framework for inter-agent communication.

We invite developers, researchers, standards bodies, and domain experts to engage with this proposal — extend it, challenge it, or build on it. The goal is a protocol that works for people, not just platforms.

---

## Appendix: Naming Note

This paper proposes the name *Delegated Agent Protocol (DAP)* as a working title. Alternative names that have been considered include:

- **AAP** — Agent Advocacy Protocol (emphasizes the user-advocacy framing)
- **ANP** — Agent Negotiation Protocol (emphasizes the negotiation layer)
- **PAP** — Personal Agent Protocol (emphasizes the individual user context)
- **CAP** — Counterpart Agent Protocol (emphasizes the peer-to-peer dynamic)

The community is invited to weigh in on naming as part of the broader discussion. The name is less important than the pattern itself.

---

*— End of Document —*
