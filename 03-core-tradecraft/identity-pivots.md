# Identity & Infrastructure Pivoting

A single selector (a username, email, or domain) rarely answers an intelligence requirement on its own. Pivoting is the discipline of turning one verified artifact into the next while strictly filtering out false positives.

---

## 1. Username Pivoting

People reuse handles across years and platforms, or follow predictable mutation patterns (`jdoe`, `j_doe`, `jdoe94`, `jdoe.sec`).

* **Assess Uniqueness First:** A handle like `shadow99` belongs to dozens of unrelated people. A rare handle like `kestrel_v42` is a high-value selector.
* **Corroborate Before Linking:** Never attribute two accounts to the same individual based on a matching username alone. Require at least **two independent corroborating signals**:
  * Identical or cropped profile imagery
  * Overlapping bios, phrasing, or language quirks
  * Shared links, crypto wallets, or cross-references
  * Consistent posting hours (timezone signature) or overlapping social graphs

---

## 2. Email Pivoting

An email address sits at the center of both personal identities and technical infrastructure:

* **Direct Search:** Query the exact address in quotes (`"user@example.com"`) and the prefix alone (`"user"`) across search engines, code repositories, and document indexes.
* **Git Commit Metadata:** Developers frequently expose personal or corporate emails inside public Git commit logs (`.patch` appended to a GitHub commit URL reveals author headers).
* **Profile & Avatar Hashes:** Services like Gravatar tie avatars to MD5/SHA-256 hashes of email addresses, enabling passive cross-platform linkages.
* **Exposure & Breach Metadata:** Lawful threat intelligence platforms can confirm *whether* an email appeared in historical third-party breaches and which platforms it registered on, without downloading or storing raw stolen credential dumps.
* **Passive Boundary:** Do not trigger "Forgot Password" flows against a target's live account; that sends security alerts directly to the target and crosses out of passive collection.

---

## 3. Domain & Infrastructure Pivoting

When investigating an organization, website, or threat actor, pivot beneath the storefront to map shared infrastructure:

| Artifact | What It Reveals |
| :--- | :--- |
| **DNS Records (`A`, `MX`, `TXT`, `NS`)** | Hosting IP, mail provider, SPF/DMARC authorized senders, domain verification tokens (Google, MS365, third-party SaaS). |
| **WHOIS / RDAP & Historical WHOIS** | Creation dates, registrar patterns, and historical registrant emails/organizations prior to privacy redaction. |
| **Certificate Transparency (CT) Logs** | Every SSL/TLS certificate ever issued for a domain, revealing unlisted subdomains (`dev.`, `vpn.`, `internal.`) and SAN (Subject Alternative Name) co-hosted domains. |
| **Passive Internet Scanners** | Services like Shodan and Censys index open ports, SSL certificate fingerprints, JARM hashes, and HTTP headers passively with zero packets sent from your machine. |
| **Web Trackers & Favicons** | Shared Google Analytics / Tag Manager IDs, AdSense IDs, or unique favicon hashes frequently tie ostensibly separate websites to the same operator. |

---

## 4. Avoiding False Positives

* **Shared Hosting Trap:** Hundreds of unrelated domains share a single IP behind Cloudflare, AWS, Wix, or shared cPanel hosts. A matching IP address on shared infrastructure proves nothing on its own.
* **Recycled Assets:** Domains expire and get bought by squatters; phone numbers get reassigned by carriers. Always check **timestamps** to confirm that two entities controlled an asset during the same window.
