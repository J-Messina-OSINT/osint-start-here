# Starter Lab 01: Infrastructure & Identity Triage (Sanitized)

**Estimated Time:** 20–30 minutes  
**Skills Tested:** Scoping, Selector Pivoting, Admiralty Grading, ACH, and BLUF Writing  
**OPSEC Note:** All domains, IP addresses, handles, and names in this exercise are 100% synthetic (using RFC 2606 reserved domains and RFC 5737 documentation IP blocks). **Do not scan or query live third-party infrastructure.**

---

## Scenario & Requirement (PIR)

Your organization's procurement team received an unsolicited logistics quote from a company calling itself **Meridian Freight Partners** (`meridian-freight.example`). Before approving a contract, leadership asks one focused question:

> **PIR:** Assess whether `meridian-freight.example` represents a legitimate, established logistics firm or a newly spun-up spoof/shell operation, and state your confidence level.

---

## Collected Raw Artifacts

Review the four sanitized passive artifacts below as if you just captured them inside your isolated VM.

### Artifact A — Public Website Snapshot (Captured `2026-11-10T14:05:00Z`)
* Homepage headline: *"Meridian Freight Partners — Trusted Global Maritime Logistics Since 2011."*
* Contact email: `dispatch@meridian-freight.example`
* Listed headquarters: `440 Harbor Blvd, Suite 900, Savannah, GA`
* Footer copyright: `© 2011–2026 Meridian Freight Partners LLC`

### Artifact B — Passive RDAP / DNS & Certificate Transparency Log (`2026-11-10T14:12:00Z`)
```text
Domain:        meridian-freight.example
Created:       2026-10-28T03:41:19Z
Registrar:     PrivacyShield Registrar Ltd.
A Record:      198.51.100.42 (Shared cloud VPS provider)
MX Record:     mail.protonmail.ch (or generic free-tier relay)
CT Log History:
  - First SSL cert ever issued: 2026-10-28 (Let's Encrypt)
  - SAN entry on same cert:     invoice-portal-meridian.example
Wayback Machine: 0 historical captures prior to 2026-11-01
```

### Artifact C — Business Registry & Address Check (`2026-11-10T14:20:00Z`)
* State corporate registry search for `"Meridian Freight Partners LLC"` in Georgia: **0 active or historical filings.**
* Reverse address search on `440 Harbor Blvd, Suite 900, Savannah, GA`: Address maps to a **commercial virtual mailbox / registered-agent office** shared by 40+ unrelated LLCs.
* Reverse image search on the "CEO headshot" (`ceo_portrait.jpg`) hosted on the About page: Exact image appears on a public stock-photography site uploaded in 2019 under the caption *"Smiling businessman in suit at port."*

### Artifact D — Anonymous Forum Mention (`2026-11-10T14:28:00Z`)
* A single newly created account (`freightwatch99`, registered 2 days ago) posted on a public shipping forum: *"Avoid Meridian Freight, total scam, they stole $40k from my cousin last week."* No invoice, proof, or corroborating replies attached.

---

## Your Tasks

Work through these four steps before opening the answer key:

1. **Grade Every Artifact (Admiralty Scale):** Assign an `A–F` / `1–6` rating to Artifacts A, B, C, and D.
2. **Identify Key Contradictions:** Which facts directly contradict the company's public claims? Which artifact is a **false-positive trap** you should *not* over-weight?
3. **Run a Quick ACH:** Weigh **H1** (*Legitimate established firm rebranding/migrating domains*), **H2** (*Fraudulent/shell storefront*), and **H0** (*Inconclusive*).
4. **Write a 3-Sentence BLUF:** Deliver a clear, decision-ready judgment with explicit confidence and probability language.

---

<details>
<summary><strong>Click to Reveal Walkthrough & Answer Key</strong></summary>

### 1. Admiralty Grading (Reference Solution)
* **Artifact A (Website Claims):** `E5` or `F5` — Self-reported claims by an unvetted entity directly contradicted by official technical and corporate records.
* **Artifact B (RDAP / CT Logs / Wayback):** `A1` or `B1` — Authoritative technical registries independently corroborating a 13-day-old domain footprint with zero prior archive history.
* **Artifact C (State Registry & Stock Photo Match):** `A1` — Authoritative public corporate database and verifiable visual provenance match.
* **Artifact D (Anonymous Forum Post):** `F6` — Brand-new, unverified anonymous account with zero supporting evidence. Do **not** cite this as proof of fraud; at most note it as uncorroborated open-source chatter.

### 2. Diagnostic Signals vs. Traps
* **High-Diagnostic Contradictions:**
  * Claims to operate *"Since 2011"*, yet the domain was created 13 days ago (`2026-10-28`), has zero Wayback history, and has zero Georgia corporate filings.
  * Executive portrait is a confirmed 2019 stock photo.
  * SSL certificate includes a secondary SAN (`invoice-portal-meridian.example`), common in business email compromise (BEC) / invoice-fraud setups.
* **Traps / Low-Diagnostic Items (Do Not Over-Weight):**
  * **Shared VPS IP (`198.51.100.42`):** Legitimate small businesses also use shared cloud hosting.
  * **Virtual Office Address:** Common for remote LLCs; suspicious only in combination with the missing corporate filing.
  * **Artifact D (`freightwatch99`):** Tempting confirmation bias bait. Relying on an uncorroborated burner post weakens your report's credibility.

### 3. ACH Verdict
* **H1 (Legitimate Rebrand):** Suffers multiple hard contradictions (no corporate filing under the stated LLC name, stolen/stock executive photo, misleading "Since 2011" claim). Eliminated as unlikely.
* **H2 (Shell / Fraudulent Storefront):** Consistent across all high-reliability technical, corporate, and visual artifacts (`A1`–`B1`). Leading hypothesis.

### 4. Sample BLUF
> **BLUF:** We assess with **High Confidence** that `meridian-freight.example` is **very likely** a newly constructed shell or fraudulent storefront rather than an established maritime logistics firm. Despite claiming operations since 2011, authoritative technical and corporate records show the domain was registered 13 days ago with no historical web presence, no Georgia LLC filing exists under the stated name, and the purported CEO headshot is a 2019 stock image. Procurement should halt engagement and request verifiable registration, insurance, and banking documentation through an independent channel before sharing sensitive information or remitting payment.

</details>
