# ASDLC v2 — Agentic Software Development Life Cycle

**A Real-Time Multi-Agent Architecture for Software Delivery Using Versioned Stage Packets, Shared Context Bus Coordination, and Convergence-Guaranteed Parallel Execution**

[![DOI](https://zenodo.org/badge/DOI/REPLACE_WITH_YOUR_ASDLC_DOI.svg)](https://doi.org/REPLACE_WITH_YOUR_ASDLC_DOI)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--5084--736X-brightgreen)](https://orcid.org/0009-0005-5084-736X)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-blue)](https://creativecommons.org/licenses/by/4.0/)
[![Series](https://img.shields.io/badge/Agenity%20Research%20Series-Paper%205-1A3F7A)](https://github.com/satya928)
[![Paper 1](https://img.shields.io/badge/Paper%201-Agenity%20Infrastructure-0A5C48)](https://zenodo.org/records/19457200)

> **Paper 5 in the Agenity Research Series** · Built on [Paper 1 — Agenity Infrastructure](https://zenodo.org/records/19457200)

---

## What is ASDLC?

ASDLC solves a fundamental problem in multi-agent AI systems: existing frameworks force agents to either work **sequentially** (wasteful, slow) or in **isolated parallel** (produces silent contradictions). Neither model delivers production-grade software reliably.

ASDLC introduces a third model — **Co-evolutionary Agent Execution (CAE)** — where all specialist agents work simultaneously through a shared live state space, continuously reading each other's provisional outputs, propagating confidence, and converging through formal stability rules.

```
User prompt (natural language)
        ↓
Prime Orchestrator  ←─────────────────────────────────┐
        ↓                                              │
┌─────────────────────────────────────────┐            │
│           Stage Agent Mesh              │            │
│   Req ── Arch ── Dev ── Test            │            │
│            │      │      │              │            │
│          Deploy── Monitor               │            │
│      Shared Context Bus (SCB)           │            │
│   [append-only · event-sourced · live]  │            │
└──────────────────┬──────────────────────┘            │
                   ↓                                   │
         CADEX Control Plane                           │
   Coherence · Drift · Knowledge                       │
   Refinement · Gate Evaluation                        │
                   ↓                                   │
       Stage Packets + Gate Score                      │
                   ↓                                   │
       Human Checkpoints (7 mandatory)                 │
                   ↓                                   │
         Deliverable + Audit Trail                     │
                   ↓                                   │
  Playbook Compression → Global Knowledge Graph ───────┘
```

---

## Key Contributions

| Contribution | What it does |
|---|---|
| **Shared Context Bus (SCB)** | Append-only event-sourced coordination substrate — all agents publish and subscribe simultaneously |
| **Stage Packet Schema** | Universal versioned contract every agent emits — objective, confidence, artifacts, risks, rollback hint |
| **Confidence Propagation** | Four tiers (Speculative → Provisional → Working → Final) — downstream agents weight work by upstream confidence |
| **State Consistency Model** ⭐ *new in v2* | Event-sourced versioned state with version declaration rules — eliminates silent multiple realities |
| **Attention Routing Layer** ⭐ *new in v2* | Channel subscriptions + confidence-threshold filtering — prevents O(n²) token waste at scale |
| **Convergence Protocol** ⭐ *new in v2* | Formal freeze algorithm — 5 simultaneous criteria, anti-oscillation rules, stall detection |
| **CADEX Control Plane** | Five bounded sub-agents: Coherence Checker, Drift Sentinel, Knowledge Injector, Execution Refiner, Gate Evaluator |
| **Gate Score Formula** | G = w1×R + w2×A + w3×C + w4×T + w5×D + w6×M − w7×X — deterministic, auditable, domain-adjustable |
| **Conflict Arbitration** | 7-step protocol with formal authority table — conflicts resolved mid-flight, not at merge time |
| **Domain Adapter Layer** | Six built-in profiles: general, fintech, healthcare, gaming, enterprise, startup |
| **Human Checkpoint Map** | 7 hard-coded mandatory stop points — safety envelope for autonomous delivery |
| **Playbook Compression** | Post-run learning — every delivery makes future runs faster and cheaper |

---

## Why This Is Different From Existing Frameworks

| Feature | CrewAI | AutoGen | LangGraph | OpenAI Swarm | **ASDLC v2** |
|---|:---:|:---:|:---:|:---:|:---:|
| Live shared state (SCB) | ✗ | ✗ | Partial | ✗ | **✓** |
| Append-only event-sourced state | ✗ | ✗ | ✗ | ✗ | **✓** |
| Confidence-weighted outputs | ✗ | ✗ | ✗ | ✗ | **✓** |
| Attention routing / channel subscriptions | ✗ | ✗ | ✗ | ✗ | **✓** |
| Formal convergence protocol | ✗ | ✗ | ✗ | ✗ | **✓** |
| Real-time conflict arbitration | ✗ | Partial | ✗ | ✗ | **✓** |
| Deterministic gate scoring formula | ✗ | ✗ | ✗ | ✗ | **✓** |
| SDLC-stage decomposition | ✗ | ✗ | ✗ | ✗ | **✓** |
| Domain-adaptable profiles | ✗ | ✗ | ✗ | Partial | **✓** |
| Verifiable ledger audit trail | ✗ | ✗ | ✗ | ✗ | **✓** |
| Post-run playbook learning | ✗ | ✗ | ✗ | ✗ | **✓** |

---

## Repository Structure

```
agenity-asdlc/
│
├── README.md                                         ← you are here
│
├── paper/
│   ├── ASDLC_v2_Unified_Master_Specification.pdf    ← main paper (read this first)
│   └── ASDLC_v2_Unified_Master_Specification.docx  ← editable source
│
├── schemas/
│   ├── stage_packet_schema.json                     ← Stage Packet JSON schema
│   ├── scb_event_envelope.json                      ← SCB event envelope schema
│   ├── domain_profile_schema.json                   ← Domain Profile schema
│   └── README.md                                    ← schema usage guide
│
├── diagrams/
│   ├── asdlc_system_overview.png                    ← full system diagram
│   ├── scb_channel_topology.png                     ← attention routing channels
│   └── convergence_algorithm.png                    ← freeze protocol flowchart
│
├── examples/
│   ├── fintech_api_run.md                           ← example ASDLC run (fintech)
│   ├── healthcare_saas_run.md                       ← example ASDLC run (healthcare)
│   └── startup_mvp_run.md                           ← example ASDLC run (startup)
│
├── CITATION.cff                                     ← machine-readable citation
├── LICENSE                                          ← CC BY 4.0
└── CHANGELOG.md                                     ← version history
```

---

## Specification Contents (20 Sections)

| # | Section | Highlights |
|---|---|---|
| 1 | What is New in v2 | Synthesis of two research conversations, three new stability mechanisms |
| 2 | System Architecture Overview | Five layers, agent mesh, SCB |
| 3 | Stage Agent Definitions | Default mesh + 6 optional domain agents |
| 4 | Universal Stage Packet | Full JSON schema, 7 status states, confidence formula |
| 5 | Shared Context Bus | Event envelope, 10 message types, channel topology |
| **6** | **State Consistency Model** | **⭐ New — event-sourced state, version declaration rules** |
| **7** | **Attention Routing Layer** | **⭐ New — 14 channels, confidence-threshold filtering** |
| **8** | **Convergence Protocol** | **⭐ New — freeze algorithm, anti-oscillation rules** |
| 9 | CADEX Control Plane | Five bounded sub-functions, triggers, outputs |
| 10 | Gate Score Formula | Weighted formula, stage-specific profiles, 4 decision outcomes |
| 11 | Conflict Arbitration Protocol | 7-step lifecycle, authority table, escalation path |
| 12 | Domain Adapter Layer | Profile schema, 6 built-in profiles with weight overrides |
| 13 | Human Checkpoint Map | 7 mandatory stop points with trigger conditions |
| 14 | Cost Governor | Budget envelope, per-agent allocation, 4 budget behaviours |
| 15 | Ledger Integration | 8 event classes, on-chain vs off-chain split |
| 16 | Playbook Compression | PlaybookSeed schema, 5 pattern types, promotion rules |
| 17 | Benchmark Framework | 10 metrics, 6 baselines including CrewAI and solo delivery |
| 18 | Minimal Execution Algorithm | 24-step pseudocode end-to-end |
| 19 | Novelty Claims vs Prior Work | 12-feature comparison table |
| 20 | Recommended Paper Structure | 16-section academic paper outline |

---

## Quick Start — Reading Order

1. **Read the abstract** — first 2 pages of the PDF
2. **Understand the architecture** — Section 2 + Section 5 (SCB)
3. **Study the Stage Packet** — Section 4 (the core contract everything depends on)
4. **Learn the three new mechanisms** — Sections 6, 7, 8
5. **See the full algorithm** — Section 18 (24-step pseudocode)
6. **Check novelty claims** — Section 19 (comparison table)

---

## Agenity Research Series

| # | Title | Status |
|---|---|---|
| **1** | Agenity: Infrastructure for Persistent Autonomous Agents | ✅ [Published v1.2](https://zenodo.org/records/19457200) |
| **2** | Agent Brain Architecture | 🔄 In progress |
| **3** | Skill Genome: Agent Genetics and Capability Inheritance | 📋 Planned |
| **4** | Agent Splitting and Lite Agent Architecture | 📋 Planned |
| **5** | **ASDLC v2: Agentic Software Development Life Cycle** | ✅ **This paper** |
| **6** | Agent Labor Markets and Owner Revenue Models | 📋 Planned |
| **7** | Reputation Systems for Autonomous Economic Agents | 📋 Planned |
| **8** | Governance and Safety in Persistent Agent Ecosystems | 📋 Planned |
| **9** | Memory Inheritance Across Descendant Agents | 📋 Planned |
| **10** | Agenity Benchmark Suite | 📋 Planned |
| **11** | Agent Society Simulation: Emergent Markets, Guilds, Family Structures | 📋 Planned |
| **12** | Human-Agent Co-Governance in Persistent Multi-Agent Civilisations | 📋 Planned |

---

## Citation

```bibtex
@techreport{chirravuri2026asdlc,
  title       = {ASDLC v2: A Real-Time Multi-Agent Architecture for Software Delivery
                 Using Versioned Stage Packets, Shared Context Bus Coordination, and
                 Convergence-Guaranteed Parallel Execution},
  author      = {Chirravuri, Sastry},
  year        = {2026},
  month       = {April},
  institution = {Independent Researcher},
  type        = {Technical Report},
  note        = {Agenity Research Series, Paper 5},
  doi         = {REPLACE_WITH_YOUR_ASDLC_DOI},
  url         = {https://doi.org/REPLACE_WITH_YOUR_ASDLC_DOI},
  orcid       = {0009-0005-5084-736X}
}
```

---

## Related Work

| Paper / Project | Relation | Link |
|---|---|---|
| Agenity Paper 1 | Foundation this paper builds on | [zenodo.org/records/19457200](https://zenodo.org/records/19457200) |
| LangGraph | Agent orchestration framework (comparison baseline) | [github.com/langchain-ai/langgraph](https://github.com/langchain-ai/langgraph) |
| CrewAI | Role-based multi-agent framework (comparison baseline) | [github.com/crewAIInc/crewAI](https://github.com/crewAIInc/crewAI) |
| Microsoft AutoGen | Collaborative agent framework (comparison baseline) | [github.com/microsoft/autogen](https://github.com/microsoft/autogen) |
| MemGPT | Tiered memory for agents | [github.com/cpacker/MemGPT](https://github.com/cpacker/MemGPT) |

---

## Author

**Sastry Chirravuri** — Independent Researcher

[![ORCID](https://img.shields.io/badge/ORCID-0009--0005--5084--736X-brightgreen)](https://orcid.org/0009-0005-5084-736X)
[![GitHub](https://img.shields.io/badge/GitHub-satya928-181717?logo=github)](https://github.com/satya928)
[![Email](https://img.shields.io/badge/Email-satyavenkat928%40gmail.com-red)](mailto:satyavenkat928@gmail.com)

---

## License

[Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

---

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for full version history.

---

*⭐ Star this repository to follow the Agenity Research Series as new papers are published.*
