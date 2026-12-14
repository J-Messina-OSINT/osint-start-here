# Intelligence Brief Template (BLUF)

Use this template to convert raw collection into a decision-ready product. Strip out tool output, screenshots without context, and chronological "what I clicked" diaries—lead with the answer.

---

```markdown
# [TITLE: Concise, Actionable Subject Line]

| Field | Value |
| :--- | :--- |
| **Report ID** | `OSINT-YYYY-MM-DD-001` |
| **Date (UTC)** | `YYYY-MM-DDTHH:MM:SSZ` |
| **Handling / TLP** | `TLP:CLEAR` / `TLP:GREEN` / `TLP:AMBER` |
| **Analyst** | `[Name / Handle]` |
| **PIR / Scope** | `[State the exact intelligence question answered]` |
| **Overall Confidence** | `[Low / Moderate / High]` |

---

## Bottom Line Up Front (BLUF)

[Write 2–4 sentences maximum. State the core conclusion, who or what is involved, the impact or relevance to the decision-maker, and your overall confidence level. A busy executive should understand the entire assessment from this paragraph alone.]

---

## Key Judgments

* **Judgment 1:** We assess with **[High / Moderate / Low] confidence** that **[Entity/Actor]** is **[almost certainly / very likely / likely / unlikely]** `[specific assessment]`, based on `[primary corroborating sources]`.
* **Judgment 2:** `[State second key takeaway clearly, separating observed fact from analytical inference.]`
* **Judgment 3:** `[State impact, trajectory, or what would change your assessment.]`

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
* **Collection Gap:** `[State what could not be verified passively and why (e.g., privacy-redacted records, deleted channel
