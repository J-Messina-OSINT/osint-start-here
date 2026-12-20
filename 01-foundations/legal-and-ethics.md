# Legal Boundaries, Ethics & Evidence Preservation

Open-source collection operates in public space, but "publicly visible" does not mean "anything goes." Disciplined tradecraft protects both the analyst and innocent bystanders.

> *Note: This guide covers operational doctrine, not formal legal counsel. Always verify jurisdiction-specific laws and organizational policies before collecting.*

---

## 1. Passive vs. Active Collection

Stay strictly on the passive side of the line unless you hold explicit written authorization.

| Passive OSINT (In Scope) | Active / Intrusive (Out of Scope) |
| :--- | :--- |
| Reading public web pages, registries, and archives | Bypassing logins, paywalls, or authentication controls |
| Querying public DNS, WHOIS, CT logs, and search indexes | Active port scanning, vulnerability probing, or fuzzing |
| Reviewing open social media, forums, and public channels | Credential stuffing, phishing, or pretexting for private data |
| Archiving publicly posted files and metadata | Downloading or redistributing stolen breach dumps containing live PII |

### Law vs. Terms of Service (ToS)
Violating a platform's Terms of Service (such as scraping or operating a research account) is not always a criminal offense, but it can still result in account termination, IP bans, or civil liability depending on jurisdiction and scope. Know the distinction and document your risk tolerance before engaging.

---

## 2. Ethical Guardrails

* **Proportionality:** Collect only what is necessary to answer the intelligence requirement. Do not pull data on uninvolved family members, minors, or bystanders simply because it is accessible.
* **No Doxxing or Vigilantism:** Do not publish personal home addresses, phone numbers, medical data, or private identifiers. Report criminal threats through proper institutional or law enforcement channels.
* **Minimize Target Footprint:** Never interact with, message, or provoke a target unless operating under an approved, compartmentalized HUMINT mandate.

---

## 3. Evidence Preservation & Chain of Custody

Open-source content vanishes quickly: posts get deleted, domains drop, and pages are silently edited. Preserve artifacts cleanly at the moment of collection:

1. **Standardize Time in UTC:** Record all collection timestamps in ISO-8601 UTC format (`YYYY-MM-DDTHH:MM:SSZ`) to prevent timezone errors during cross-source timeline reconstruction.
2. **Archive Before Analyzing:** Capture both a local copy (full-page capture/MHTML/PDF + raw media) and, where OPSEC permits, a third-party timestamped archive (e.g., Wayback Machine or archive.today). *Do not submit sensitive target URLs to public archivers if doing so tips off the target.*
3. **Hash Original Artifacts:** Generate a `SHA-256` hash immediately after downloading any file, image, or webpage capture and log it alongside the URL and UTC timestamp.
4. **Never Modify Originals:** Keep a read-only `raw/` capture directory and perform all cropping, annotations, or parsing on working copies.
