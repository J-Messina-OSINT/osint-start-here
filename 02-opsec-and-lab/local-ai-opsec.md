# Local AI & LLM Operational Security

Large Language Models are force multipliers for OSINT, especially for translating foreign-language posts, writing parsers, normalizing messy logs, and summarizing long threads. They are also one of the fastest ways to leak an active investigation.

---

## 1. The Cloud LLM Risk

When you paste raw investigative data into a consumer cloud AI interface, you lose custody of that data:

* **Retention & Review:** Prompts may be logged, cached, used for model training, or flagged for human trust-and-safety review, especially when analyzing extremist, cybercrime, or threat-actor material.
* **Operational Leakage:** Querying specific usernames, unpublished IOCs, or target names creates an external record linking your account and IP to an active investigation.
* **PII & Legal Exposure:** Uploading unredacted personal data, breach excerpts, or client details to third-party servers can violate privacy laws (GDPR/CCPA), NDAs, and chain-of-custody standards.

---

## 2. Data Classification Before Prompting

Sort every piece of data before deciding where it can be processed:

| Sensitivity | Examples | Permitted Environment |
| :--- | :--- | :--- |
| **Green (Public / Generic)** | Writing regex, Python scripts, search operator syntax, general analytical frameworks | Standard cloud LLMs |
| **Yellow (Sanitized)** | Anonymized text with names/domains swapped to placeholders (`ACTOR_A`, `DOMAIN_1`), public news articles | Enterprise Zero-Data-Retention (ZDR) API or Local LLM |
| **Red (Sensitive / Raw)** | Live target identifiers, PII, raw dark-web/Telegram dumps, unpublished IOCs, active persona text | **Local / Offline AI only** |

---

## 3. Building a Local OSINT AI Stack

Modern quantized models run smoothly on consumer GPUs (8–16 GB VRAM) or CPU-only setups with zero external network calls:

* **Inference Runtime:** Run `Ollama`, `llama.cpp`, or `LM Studio` inside a firewalled host or isolated lab environment with outbound internet blocked during inference.
* **Core Local Use Cases:**
  * **Translation & Slang Triage:** First-pass translation of foreign-language posts, regional idioms, and forum jargon before manual verification.
  * **Audio & Video Transcription:** Run local `Whisper` models to transcribe voice notes, videos, and radio/stream captures without uploading media to cloud services.
  * **Entity Extraction & Formatting:** Pull dates, handles, domains, and crypto addresses out of raw text into structured JSON or CSV for analysis.
  * **Code & Parser Generation:** Draft quick normalization scripts on offline datasets.

---

## 4. Analytical Guardrails: Processing, Not Sourcing

Never treat an LLM output as verified intelligence.

* **LLMs Are Processors, Not Search Engines:** Use AI to translate, cluster, or reformat **evidence you already collected**; never ask it to recall WHOIS history, confirm an identity, or supply citations from memory.
* **Hallucination Risk:** Models routinely invent plausible-looking URLs, dates, translations, and technical facts when text is ambiguous.
* **Verify Against Raw Captures:** Every translated quote, extracted indicator, or summary that enters a finished brief must be checked line-by-line against your preserved original artifact (`raw/`).
