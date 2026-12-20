# Start Here: OSINT

**A methodology-first baseline for Open Source Intelligence, built to give newcomers a structured starting point and practitioners a disciplined operational reference.**

**Ecosystem:** `osint-start-here` *(Foundations Hub)* | [Python Automation](https://github.com/J-Messina-OSINT/osint-python-automation) *(Automation Spoke)* | [Slavic OSINT](https://github.com/J-Messina-OSINT/slavic-osint-start-here) *(Language Spoke)* | [Distributed RF OSINT](https://github.com/J-Messina-OSINT/distributed-rf-osint) *(RF/SDR Spoke)* | [Russian Dark-Web CTI](https://github.com/J-Messina-OSINT/ru-darkweb-cti) *(CTI Flagship)*

**Companion Essay:** Read [Why Most OSINT Fails Before the First Search](https://jmessinaosint.substack.com/p/why-most-osint-fails-before-the-first) on **[Signal & Source](https://jmessinaosint.substack.com/)**.

---
## Why This Exists

Most beginner OSINT repositories are giant link dumps of tools that break, paywall, or disappear within a year. Tools are temporary; tradecraft is durable.

This guide focuses on the analytical discipline, operational security, and core collection workflows that hold up regardless of which platform or toolset you use. It is designed to build a reliable foundation before you step into specialized or adversarial environments.

### Who This Is For
* **Newcomers:** A sequential, zero-fluff roadmap from basic intelligence concepts to writing your first finished brief.
* **Practitioners & Veterans:** A clean baseline SOP for OPSEC hygiene, structured analysis, reporting standards, and onboarding junior analysts.

---

## Core Doctrine

1. **Requirements drive collection.** Define the intelligence question before opening a single tool.
2. **OPSEC precedes action.** Establish isolation, attribution hygiene, and containment before touching live targets.
3. **Separate observation from judgment.** Vet sources, track bias, and state explicit confidence levels.
4. **Deliver intelligence, not screenshots.** Raw data is noise until it is verified, contextualized, and structured for a decision-maker.

---

## Learning Path

Work through these modules in order. Do not skip operational security to jump straight into collection.

| Stage | Module | Focus |
| :--- | :--- | :--- |
| **01** | [`01-foundations/`](./01-foundations) | The intelligence cycle, structured analytic techniques (ACH), confidence language, source vetting, and legal boundaries. |
| **02** | [`02-opsec-and-lab/`](./02-opsec-and-lab) | VM isolation, browser and DNS hygiene, research persona (sock puppet) fundamentals, and local AI OPSEC. |
| **03** | [`03-core-tradecraft/`](./03-core-tradecraft) | Advanced search operators, web archives, identity and infrastructure pivoting, SOCMINT, and media/GEOINT verification. |
| **04** | [`04-reporting-and-labs/`](./04-reporting-and-labs) | BLUF reporting templates, source evaluation matrices, and sanitized starter exercises with walkthroughs. |

---

## Moving Beyond the Basics (Specializations)

Once the fundamentals and lab isolation become second nature, branch into the domain-specific spokes in this ecosystem:

* **[Python Automation for OSINT](https://github.com/J-Messina-OSINT/osint-python-automation):** OPSEC-safe HTTP/Tor networking, automated `SHA-256` chain-of-custody manifests, IOC extraction and defanging, passive Certificate Transparency parsing, and automated BLUF briefs.
* **[Slavic Languages for OSINT](https://github.com/J-Messina-OSINT/slavic-osint-start-here):** East, West, and South Slavic tradecraft (`RU/UK/PL/CS/BG/SR`), including Cyrillic/Latin script matrices, transliteration pivots, official corporate registries, and name-variant expansion.
* **[Distributed RF OSINT](https://github.com/J-Messina-OSINT/distributed-rf-osint):** Passive USB SDR collection paired with AllStarLink v3 (`ASL3`), Tailscale WireGuard mesh networking, and Starlink across stationary and mobile edge nodes.
* **[Russian Dark-Web CTI](https://github.com/J-Messina-OSINT/ru-darkweb-cti)** *(Private, Pre-Submission)*: Russian cyber-proxy attribution framework (2020–2025 dataset and rubric), Cyrillic OPSEC/HUMINT tradecraft, containerized Tor/Telegram collectors, local Ollama triage, and STIX 2.1 export.

---

## Ethics & Scope

This repository covers **passive, lawful open-source collection** for defensive cybersecurity, threat intelligence, journalism, and research.

* **In Scope:** Publicly accessible data, structured analytical frameworks, defensive OPSEC, and sanitized training exercises.
* **Out of Scope:** Unauthorized system access, credential stuffing, active exploitation, harassment, or doxxing. No live PII, breach dumps, or raw target data are hosted in this repository.

---

## Quick Start

1. Read `01-foundations/` to lock in how collection questions and analytical rigor work.
2. Stand up a dedicated, isolated research environment using `02-opsec-and-lab/`.
3. Practice the workflows in `03-core-tradecraft/` and produce a complete report using the templates in `04-reporting-and-labs/`.

---

## License

Released under the [MIT License](./LICENSE). Use, adapt, and share with attribution.
