# The Intelligence Cycle in OSINT

Open Source Intelligence is not Google searching; it is the disciplined conversion of publicly available information into verified, decision-ready intelligence. Without a structured cycle, investigations turn into unfocused rabbit holes.

---

## The Six Phases

| Phase | Core Question | OSINT Output |
| :--- | :--- | :--- |
| **1. Direction & Requirements** | What exact decision or question needs to be answered? | Priority Intelligence Requirements (PIRs) and scope limits. |
| **2. Collection Planning** | Where does the answer likely live, and what risks apply? | Source list, pivot strategy, and OPSEC tier selection. |
| **3. Collection** | What raw data can be gathered passively? | Archived pages, metadata, records, media, and screenshots. |
| **4. Processing & Exploitation** | How do we make raw data usable? | Translation, transcription, deduplication, normalization, hashing. |
| **5. Analysis & Production** | What does this mean, and how sure are we? | Assessed findings, competing hypotheses, confidence levels, finished brief. |
| **6. Dissemination & Feedback** | Who needs this, in what format, and what changed? | Delivered report and refined follow-up requirements. |

---

## Step 1: Scoping Before Searching

Before opening a browser or running a script, write down three constraints:

1. **Intelligence Question (PIR):** Define a specific, answerable question.
   * *Weak:* "Research Company X."
   * *Strong:* "Identify infrastructure, key executives, and sanctioned supply-chain ties linked to Company X between 2023 and 2026."
2. **Collection Boundaries:** Define what is strictly out of scope (e.g., personal family members, non-public portals, active scanning).
3. **Stop Condition:** Decide what constitutes "good enough" to answer the requirement. Open-source data is infinite; your time is not.

---

## Pivoting Discipline

Collection rarely moves in a straight line. Each confirmed artifact becomes a **selector** for the next pivot:

> Username -> Email Address -> Domain Registration -> Hosting ASN -> Co-hosted Infrastructure -> Related Personas

Log every pivot in a running collection sheet with the **UTC timestamp**, **source URL**, and **selector used**. If you cannot trace how you got from Artifact A to Artifact B, you cannot defend the conclusion.

---

## Common Failure Modes

* **Tool-First Thinking:** Running a target through 20 automated tools before understanding what you are looking for.
* **Collection Hoarding:** Saving gigabytes of raw captures without ever transitioning to analysis.
* **Premature Conclusion:** Stopping collection the moment you find a single piece of data that confirms your initial hunch.
