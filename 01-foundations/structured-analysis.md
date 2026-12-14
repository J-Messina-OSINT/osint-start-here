# Structured Analysis & Source Vetting

Raw open-source data is noisy, incomplete, and frequently manipulated. Structured Analytic Techniques (SATs) exist to separate what you **observed** from what you **infer**, and to catch cognitive blind spots before they enter a report.

---

## 1. Cognitive Traps to Guard Against

* **Confirmation Bias:** Seeking or over-weighting evidence that supports your working theory while ignoring contradictions.
* **Anchoring:** Locking onto the first plausible lead (e.g., a matching username) and failing to adjust when new facts emerge.
* **Mirror Imaging:** Assuming a target or adversary thinks, operates, or values OPSEC the same way you do.
* **Availability Heuristic:** Overestimating the likelihood of patterns simply because you saw them recently or they were easy to find.

---

## 2. Core Structured Analytic Techniques

### Key Assumptions Check
Before finalizing any assessment, list every unverified premise your conclusion depends on. Ask: *"If this single assumption is false, does my whole judgment collapse?"*

### Analysis of Competing Hypotheses (ACH)
When attribution, intent, or identity is uncertain:
1. List all plausible hypotheses (including the null hypothesis: *"These two entities are unrelated"*).
2. List all significant evidence and absences of evidence.
3. Score each piece of evidence against every hypothesis (`Consistent`, `Inconsistent`, `Neutral`).
4. **Focus on disconfirming evidence.** The strongest hypothesis is not the one with the most supporting clues—it is the one with the fewest hard contradictions.

### Devil's Advocacy
Assign yourself (or a peer) five minutes to argue the exact opposite of your conclusion using the same dataset. Any gap that emerges goes straight into your report's caveats.

---

## 3. Source Evaluation (The Admiralty / NATO System)

Grade the **source** and the **information** independently. A reliable source can pass along bad info; an unreliable source can occasionally leak real data.

| Source Reliability | Information Credibility |
| :--- | :--- |
| **A** — Completely reliable | **1** — Confirmed by other independent sources |
| **B** — Usually reliable | **2** — Probably true |
| **C** — Fairly reliable | **3** — Possibly true |
| **D** — Not usually reliable | **4** — Doubtful |
| **E** — Unreliable | **5** — Improbable |
| **F** — Reliability cannot be judged | **6** — Truth cannot be judged |

*Example:* A first-time anonymous Telegram post corroborated by independent satellite imagery and corporate registry filings might be logged as **F1** (source unproven, fact independently confirmed).

---

## 4. Confidence & Estimative Language

Never blur probability (how likely an event is) with confidence (how solid your underlying evidence is).

### Confidence Levels
* **High Confidence:** Judgments based on high-quality, corroborated information from multiple independent sources with minimal analytical gaps.
* **Moderate Confidence:** Information is credibly sourced and plausible, but lacks full corroboration or contains notable gaps.
* **Low Confidence:** Information is fragmented, uncorroborated, single-source, or subject to significant deception risk.

### Probability Yardstick
Use consistent phrasing rather than vague words like *"could"* or *"might"*:
* **Almost Certain:** 95–99%
* **Very Likely:** 80–95%
* **Likely:** 55–80%
* **Roughly Even Chance:** 45–55%
* **Unlikely:** 20–45%
* **Very Unlikely:** 5–20%
* **Remote:** 1–5%
---

## 5. Attribution Discipline & Auditing Public Reports

When analyzing threat actors or reviewing third-party intelligence reports, separate **who executed an activity** from **who directed it**, and never treat different institutional genres as interchangeable.

### The Two-Tier Attribution Rule
Always assign two distinct assessments whenever sponsor or state linkage is in question:
1. **Organizational Identity (Technical / Operational):** Confidence that specific infrastructure, accounts, or malware belong to a named group or individual.
2. **Sponsor / State Direction (Strategic):** The assessed governance relationship, moving from lowest to highest evidentiary bar:
   * **Autonomous / Criminal:** Independent operation with no verified state tie.
   * **Passive Tolerance (Sanctioning):** Safe harbor or non-enforcement in exchange for domestic non-interference.
   * **Orchestration:** Informal alignment, shared target lists, or material encouragement without direct command.
   * **Delegation:** Direct tasking, funding, or operational command and control.

### Indicator Composition Over Volume
Accumulating massive volumes of tactical and financial OSINT (domains, malware hashes, wallet flows, even seized server logs) reliably proves **organizational identity**—not state command. Crossing from passive tolerance into **orchestration** or **delegation** requires corroborated operational or strategic indicators (such as direct handler links, APT infrastructure overlap, or synchronized geopolitical targeting).

### Auditing Third-Party Sources by Genre & ETR
Different institutions publish under different evidentiary mandates—do not equate them on a single confidence scale:

| Document Genre | Governing Standard | Typical Blind Spot |
| :--- | :--- | :--- |
| **Intelligence Advisories** | Estimative confidence (e.g., ICD 203 / PHIA) | May rely on unexhibited classified corroboration |
| **Criminal Indictments** | Statutory probable cause / courtroom admissibility | Intentionally omits state direction outside chargeable counts |
| **Executive Sanctions** | Statutory designation authority | High state-linkage claims with lower public exhibit detail |
| **Commercial CTI Reports** | Telemetry & public artifacts | Conservative on state ties unless overlap appears directly in telemetry |

To audit any public attribution report quickly, calculate its **Evidentiary Transparency Ratio (ETR)**:

> **ETR = (Linkage claims backed by verifiable public exhibits) ÷ (Total linkage claims asserted)**

A low ETR does not mean a report is wrong—it signals that the conclusion rests on unshown (often classified or proprietary) evidence rather than open sources alone.
