# Gaia Nexus Detection Event Reference Examples

**Version 0.2**
Conformant to Relational Signal Schema v0.3
© 2026 Sue Broughton and Gaia Nexus Pty Ltd. Licensed as set out in [LICENSE](LICENSE).

---

## Status of this document

These reference examples show the **format** of a Gaia Nexus Detection Event, so that an independent system can assess interface compatibility.

They are interface examples only. Field values are placeholders that show the type and shape of content each field carries. They do not show how Gaia Nexus observes conditions, which indicators it uses, how findings are derived, or how severity is assessed. Live events contain specific evidence and are provided only under agreement.

Version 0.2 replaces version 0.1.

---

## Where Gaia Nexus stops

Gaia Nexus observes longitudinal human and relational conditions surrounding an AI system and emits structured evidence that those conditions may have changed.

It does not determine authority, admissibility, capability, or whether execution should continue.

```
Enterprise evidence
        ↓
GAIA NEXUS RELATIONAL EVIDENCE LAYER
        ↓
Detection Event  ←  this document illustrates this boundary
        ↓
Downstream governance or execution architecture
        ↓
Authorised human disposition
```

A Detection Event is evidence, not determination. See Relational Signal Schema v0.3, Part 3.

---

## Core fields

The ten core fields are defined in Part 1 of the Relational Signal Schema and are not modified here. In these examples:

| Field | What a live event contains | Shown here as |
| --- | --- | --- |
| `event_id` | Unique identifier | Reference identifier |
| `timestamp` | ISO 8601 time the detection fired | Example time |
| `skill_id` | Library reference of the emitting capability | Withheld |
| `indicator` | The specific pattern observed | Generic description |
| `observation` | What was seen, in plain language | Placeholder text |
| `severity` | S1 to S4, as defined in Part 2 | Example level |
| `response_class` | Suggested evidence routing, advisory only | Example value |
| `basis` | Why the observation met the indicator | Placeholder text |
| `arrivals_context` | Volume, mix and marginal items in the period | Placeholder text |
| `subject_ref` | Reference to the partnership observed | Example reference |

---

## A note on `extensions`

Metadata a consuming system typically needs is carried in the optional `extensions` field, so that the invariant core defined in Part 7.2 of the schema remains unchanged.

| Key | Purpose |
| --- | --- |
| `source` | Emitting layer identity |
| `schema_version` | Schema version the event conforms to |
| `observation_window.baseline_period` | Period establishing the reference baseline |
| `observation_window.observation_period` | Period the observation describes |
| `observation_window.data_current_to` | Latest underlying data included |

Consumers requiring additional boundary metadata can extend this block by agreement.

---

## A note on `response_class`

`response_class` is emitter side routing metadata.

| Value | Meaning |
| --- | --- |
| `monitor` | Retain for aggregate observation. No routing beyond the record itself. |
| `surface_to_partnership` | Route to the partnership the event concerns. |
| `escalate_for_review` | Route beyond the partnership, to a role able to act on conditions the partnership does not control. |

**`response_class` specifies Gaia Nexus side evidence routing only. It does not prescribe, authorise, or trigger any downstream governance or execution action.**

---

## Example 1: an observation reported without escalation

```json
{
  "event_id": "GN-REF-0001",
  "timestamp": "2026-07-03T09:00:00+10:00",
  "skill_id": "withheld in reference examples",
  "indicator": "change in an oversight condition relative to an established baseline",
  "observation": "Placeholder. A live event states, in plain language, what was observed and over what period.",
  "severity": "S1",
  "response_class": "monitor",
  "basis": "Placeholder. A live event states why the observation met the indicator, and why severity is held at this level, including any benign reading.",
  "arrivals_context": {
    "volume": "Placeholder. Volume of items in the period compared with the baseline period.",
    "mix": "Placeholder. Changes in the mix of items over the period.",
    "marginal_items": "Placeholder. Number of marginal items in the period."
  },
  "subject_ref": "partnership:REF-A",
  "extensions": {
    "gaia_nexus": {
      "source": "gaia-nexus-relational-evidence-layer",
      "schema_version": "0.3",
      "observation_window": {
        "baseline_period": "2026-02-01/2026-03-31",
        "observation_period": "2026-04-01/2026-05-31",
        "data_current_to": "2026-05-31"
      }
    }
  }
}
```

**What this shows.** The interface can report a change without escalating it. Not every observation is a finding.

---

## Example 2: an observation recommended for review

```json
{
  "event_id": "GN-REF-0002",
  "timestamp": "2026-07-03T09:00:00+10:00",
  "skill_id": "withheld in reference examples",
  "indicator": "sustained change in an oversight condition across more than one observation period",
  "observation": "Placeholder. A live event states what was observed, the periods compared and any comparison holding other factors roughly constant.",
  "severity": "S3",
  "response_class": "escalate_for_review",
  "basis": "Placeholder. A live event explains why the observation is not consistent with the benign reading, and why review outside the partnership is recommended. No determination is made about oversight adequacy, capability or authority.",
  "arrivals_context": {
    "volume": "Placeholder.",
    "mix": "Placeholder.",
    "marginal_items": "Placeholder."
  },
  "subject_ref": "partnership:REF-A",
  "extensions": {
    "gaia_nexus": {
      "source": "gaia-nexus-relational-evidence-layer",
      "schema_version": "0.3",
      "observation_window": {
        "baseline_period": "2026-02-01/2026-03-31",
        "observation_period": "2026-05-01/2026-06-30",
        "data_current_to": "2026-06-30"
      }
    }
  }
}
```

**What this shows.** An S3 event recommends review by a role with standing to act. It does not halt anything, and the consuming system decides independently what, if anything, the event changes.

---

## Example 3: arrivals context unavailable

```json
{
  "event_id": "GN-REF-0003",
  "timestamp": "2026-07-03T09:00:00+10:00",
  "skill_id": "withheld in reference examples",
  "indicator": "change in an oversight condition relative to an established baseline",
  "observation": "Placeholder.",
  "severity": "S2",
  "response_class": "surface_to_partnership",
  "basis": "Placeholder. A live event states that arrivals data was unavailable and that severity is therefore capped at S2, as Part 2 of the schema requires.",
  "arrivals_context": "unavailable for this period",
  "subject_ref": "partnership:REF-B",
  "extensions": {
    "gaia_nexus": {
      "source": "gaia-nexus-relational-evidence-layer",
      "schema_version": "0.3"
    }
  }
}
```

**What this shows.** Where arrivals context is unavailable, the field says so rather than being omitted, and severity does not exceed S2.

---

## Testing interface compatibility

Organisations wishing to test interoperability with live format events, or to agree additional extension fields, can request an evaluation arrangement through [gaianexus.online](https://gaianexus.online).
