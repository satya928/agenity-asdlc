# ASDLC v2 — Schemas

This folder contains machine-readable JSON Schema (Draft 7) definitions for the three core
contracts of the ASDLC v2 architecture.

---

## Files

| File | Defines | Paper Section |
|---|---|---|
| `stage_packet_schema.json` | Universal Stage Packet — the core contract every agent emits | Section 4 |
| `scb_event_envelope.json` | Shared Context Bus event envelope — every message on the bus | Section 5 |
| `domain_profile_schema.json` | Domain Profile — customises gates, rules, and agents per domain | Section 12 |

---

## Stage Packet — Quick Reference

The Stage Packet is the most important object. Every agent must produce one that validates
against `stage_packet_schema.json`. Key fields:

```json
{
  "packet_version": "1.2.0",         // increments on every update
  "status": "provisional",           // draft | provisional | confirmed | frozen | superseded | failed | rolled_back
  "confidence": 0.78,                // agent's own confidence (0–1)
  "effective_confidence": 0.69,      // local × min(hard upstream confidences)
  "confidence_tier": "PROVISIONAL",  // SPECULATIVE | PROVISIONAL | WORKING | FINAL
  "inputs": [
    {
      "source_version": "1.3.0",     // REQUIRED — which upstream version this was built against
      "confidence_used": 0.88        // upstream confidence at time of reading
    }
  ]
}
```

**Why `source_version` is mandatory:** This is the core of the State Consistency Model (Section 6).
When an upstream agent updates their packet, all downstream agents that declared the old version
receive a `DEPENDENCY_UPDATE` event and must either reconcile against the new version or explicitly
declare they are still building against the old one. This makes drift *visible*, not silent.

---

## Confidence Tiers

| Tier | Score range | What downstream agents do |
|---|---|---|
| SPECULATIVE | 0.00 – 0.44 | Do not start dependent work |
| PROVISIONAL | 0.45 – 0.74 | Start work, mark outputs provisional |
| WORKING | 0.75 – 0.89 | Proceed normally, low rework risk |
| FINAL | 0.90 – 1.00 | Hard-depend, mark outputs final |

---

## SCB Event Types

| Type | Direction | When used |
|---|---|---|
| `SIGNAL` | Any → subscribed | Status update, confidence change, task change |
| `BROADCAST` | Any → all | Ambiguity, risk, or decision needing group response |
| `CONFLICT` | Any → CADEX + authority | Contradiction detected between two artifacts |
| `RESOLUTION` | Authority → affected | Conflict closed, losing artifact superseded |
| `DEPENDENCY_UPDATE` | Any → dependents | Upstream packet version changed |
| `CONFIRM` | Any → dependents | Packet promoted to confirmed status |
| `FREEZE` | CADEX → affected | Stage convergence confirmed |
| `GATE` | CADEX → Prime | Phase gate computed |
| `ESCALATION` | CADEX → Prime | Cannot auto-resolve, needs orchestrator/human |
| `CHECKPOINT_REQUEST` | Prime → Human | Mandatory human approval needed |

---

## Validation

To validate a Stage Packet against the schema:

```bash
# Using ajv-cli
npm install -g ajv-cli
ajv validate -s stage_packet_schema.json -d your_packet.json

# Using Python jsonschema
pip install jsonschema
python -c "
import json, jsonschema
schema = json.load(open('stage_packet_schema.json'))
packet = json.load(open('your_packet.json'))
jsonschema.validate(packet, schema)
print('Valid')
"
```

---

## Contributing

These schemas are maintained as part of the ASDLC v2 specification.
If you implement ASDLC and find schema gaps or ambiguities, open an issue in this repository.
