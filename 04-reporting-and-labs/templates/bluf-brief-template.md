# Intelligence Brief Template (BLUF)

Use this template to convert raw collection into a decision-ready product. Strip out tool output, screenshots without context, and chronological "what I clicked" diaries—lead with the answer.

---
| Field | Value |
| :--- | :--- |
| **Report ID** | `OSINT-YYYY-MM-DD-001` |
| **Date (UTC)** | `YYYY-MM-DDTHH:MM:SSZ` |
| **Handling (TLP 2.0)** | `TLP:CLEAR` / `TLP:GREEN` / `TLP:AMBER` / `TLP:AMBER+STRICT` / `TLP:RED` |
| **Analyst** | `[Name / Handle]` |
| **PIR / Scope** | `[State the exact intelligence question answered]` |
| **Evidentiary Scope** | `[Passive OSINT only / OSINT + Commercial Telemetry / etc.]` |
| **Identity Confidence** | `[Low / Moderate / High]` |
| **Sponsor / Direction** | `[N/A / Autonomous / Passive Tolerance / Orchestration / Delegation — Confidence]` |

---

## Bottom Line Up Front (BLUF)

[Write 2–4 sentences maximum. State the core conclusion, who or what is involved, the impact or relevance to the decision-maker, and your overall confidence level. A busy executive should understand the entire assessment from this paragraph alone.]

---

## Evidence & Analytical Summary

### 1. [Theme / Pivot Area — e.g., Infrastructure Overlap]
* **Observation:** `[State strictly what was observed, with UTC dates and source IDs like (SRC-01).]`
* **Assessment:** `[Explain why this matters and how it connects to the PIR.]`

### 2. [Theme / Pivot Area — e.g., Actor / Network Activity]
* **Observation:** `[Factual finding (SRC-02, SRC-03).]`
* **Assessment:** `[Context and significance.]`

---

## Key Assumptions & Information Gaps

* **Key Assumption:** `[List any unverified premise that, if proven false, would materially alter the BLUF.]`
* **Collection Gap:** `[State what could not be verified passively and why (e.g., privacy-redacted records, deleted channel, or geoblocked registry).]`
* **What Would Change Our Mind:** `[Define the specific new evidence or authoritative contradiction that would alter or overturn the BLUF judgment.]`

---

## Recommended Actions

1. `[Actionable decision or next passive collection step tied directly to the PIR.]`
2. `[Verification check or risk mitigation step before operational action.]`

---

## Sources & Evidence Appendix

| Source ID | Captured (UTC) | Source / Platform | SHA-256 Prefix | Admiralty Grade |
| :--- | :--- | :--- | :--- | :---: |
| `SRC-01` | `YYYY-MM-DDTHH:MM:SSZ` | `[Authoritative registry / CT log / archived page]` | `[12-char hash]` | `A1` |
| `SRC-02` | `YYYY-MM-DDTHH:MM:SSZ` | `[Corroborating public source]` | `[12-char hash]` | `B2` |

*Defang all malicious or unverified indicators (`hxxps://`, `[.]`, `[@]`) before sharing this brief.*
