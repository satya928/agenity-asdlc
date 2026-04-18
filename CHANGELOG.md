# Changelog — ASDLC v2

All notable changes to this specification are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/).

---

## [1.0.0] — April 2026

### Initial Release

**Full formal specification published.** This version constitutes the first complete
specification of the ASDLC v2 architecture across 20 sections.

#### Added
- **System Architecture Overview** — five-layer model: Prime Orchestrator, Stage Agent Mesh,
  Shared Context Bus, CADEX Control Plane, Stability Layer
- **Universal Stage Packet schema** — full JSON specification with 7 status states,
  confidence tiers, version declaration, rollback hint, and ledger anchor flag
- **Effective confidence formula** — `effective_confidence = local × min(hard upstream confidences)`
  with four propagation tiers (Speculative, Provisional, Working, Final)
- **Shared Context Bus (SCB)** — append-only event-sourced substrate with 10 typed message
  classes and full event envelope schema
- **State Consistency Model** ⭐ — event-sourced versioned state with mandatory version
  declaration rules, 5 consistency invariants, and visible drift tracking
- **Attention Routing Layer** ⭐ — 14-channel topic topology with per-agent subscription
  definitions and confidence-threshold filtering rules
- **Convergence Protocol** ⭐ — formal freeze algorithm with 5 simultaneous criteria,
  pseudocode implementation, stall detection, and anti-oscillation rules
- **CADEX Control Plane** — decomposed into 5 bounded sub-agents: Coherence Checker,
  Drift Sentinel, Knowledge Injector, Execution Refiner, Gate Evaluator
- **Gate Score Formula** — G = w1×R + w2×A + w3×C + w4×T + w5×D + w6×M − w7×X
  with stage-specific weight profiles and 4 gate decision outcomes
- **Conflict Arbitration Protocol** — 7-step lifecycle, authority hierarchy table,
  escalation path from peer → CADEX → Orchestrator → Human
- **Domain Adapter Layer** — DomainProfile schema with 6 built-in profiles
  (general, fintech, healthcare, gaming, enterprise, startup)
- **Mandatory Human Checkpoint Map** — 7 hard-coded stop points with trigger conditions,
  blocking status, and what the human approves
- **Cost Governor** — BudgetEnvelope schema, per-agent allocation, 4 budget alert behaviours
- **Ledger Integration** — 8 LedgerEvent classes with on-chain vs off-chain split,
  consistent with Agenity Paper 1 hybrid blockchain model
- **Playbook Compression Layer** — PlaybookSeed schema, 5 pattern types, trust-gate
  promotion rules linking to Global Knowledge Graph
- **Benchmark Framework** — 10 metrics, 6 comparison baselines
- **Minimal Execution Algorithm** — 24-step end-to-end pseudocode
- **Novelty Claims Table** — 12 features compared against CrewAI, AutoGen, LangGraph,
  OpenAI Swarm, BMAD
- **Recommended Academic Paper Structure** — 16-section outline for the journal submission

#### Builds on
- Agenity Paper 1 v1.2 — persistent agent identity, reputation, ledger, lifecycle
- Agenity Paper 2 (in progress) — agent brain architecture, lite agent spawn
- Agenity Paper 4 (planned) — lite agent splitting, merge-back protocol

---

## [Upcoming]

### Planned additions
- `schemas/stage_packet_schema.json` — machine-readable JSON Schema (Draft 7)
- `schemas/scb_event_envelope.json` — SCB event envelope JSON Schema
- `schemas/domain_profile_schema.json` — Domain Profile JSON Schema
- `diagrams/` — architecture diagrams as PNG exports
- `examples/` — three annotated ASDLC runs (fintech, healthcare, startup)
- v1.1 — formal references section linking to related academic literature
