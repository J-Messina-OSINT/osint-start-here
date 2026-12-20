# Source Evaluation, Pivot Log & ACH Matrix

Maintain this sheet live during collection. It enforces traceability (how you moved from Selector A to Artifact B), preserves chain of custody, and feeds directly into your finished brief.

---

## 1. Collection & Pivot Log

Grade every source independently using the Admiralty/NATO scale from `01-foundations/structured-analysis.md` (`A–F` for source reliability, `1–6` for information credibility).

| Source ID | Captured (UTC) | Input Selector | Platform / Source | Artifact Summary | Archive / Local Path | SHA-256 Hash | Admiralty Grade |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :---: |
| `SRC-01` | `YYYY-MM-DDTHH:MMZ` | `[e.g., domain.test]` | `[e.g., CT Logs]` | `[Observed SAN subdomain]` | `raw/src-01.json` | `[full hash]` | `A1` |
| `SRC-02` | `YYYY-MM-DDTHH:MMZ` | `[e.g., handle_01]` | `[e.g., Telegram]` | `[Channel bio & numeric ID]` | `raw/src-02.pdf` | `[full hash]` | `F3` |
| `SRC-03` | `YYYY-MM-DDTHH:MMZ` | `[e.g., 192.0.2.10]` | `[e.g., Passive DNS]` | `[Co-hosted legacy domain]` | `raw/src-03.txt` | `[full hash]` | `B2` |

---

## 2. Mini Analysis of Competing Hypotheses (ACH)

Use this table whenever attribution or intent is contested. Score each artifact against every hypothesis (`+` Consistent, `-` Inconsistent, `0` Neutral / Not Applicable). **Eliminate hypotheses with the most hard contradictions (`-`), not the fewest confirmations.**

| Evidence ID | Observed Fact / Absence of Evidence | H1: `[Primary Theory]` | H2: `[Alternative Theory]` | H0: `[Null / Unrelated]` | Diagnostic Value |
| :--- | :--- | :---: | :---: | :---: | :--- |
| `SRC-01` | `[Fact observed]` | `+` | `-` | `-` | High |
| `SRC-02` | `[Fact observed]` | `+` | `+` | `0` | Low |
| `SRC-03` | `[Contradictory fact or gap]` | `-` | `+` | `+` | High |
| **Contradiction Count (`-`)** | *Total hard inconsistencies* | **1** | **1** | **1** | N/A |

### Analytical Notes
* **Most Diagnostic Evidence:** `[List the 1–2 artifacts that actually separate H1 from H2.]`
* **What Would Change My Mind:** `[Define the exact future observation that would overturn your leading hypothesis.]`
