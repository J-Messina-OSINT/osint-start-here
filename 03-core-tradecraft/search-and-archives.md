# Advanced Search & Web Archives

Effective OSINT starts with precision querying, not clicking through ten pages of noise. Different search engines maintain different indexes, censorship filters, and crawling cadences; relying on Google alone guarantees blind spots.

---

## 1. Multi-Engine Strategy

| Engine | Primary Strength |
| :--- | :--- |
| **Google** | Broadest Western web index, strong document/PDF indexing, date filtering (`before:` / `after:`). |
| **Yandex** | Superior Cyrillic/Eastern European indexing, strong facial/landmark reverse image search, often surfaces pages de-indexed elsewhere. |
| **Bing** | Useful secondary index for North American/corporate pages and IP/domain overlap (`ip:` operator). |
| **Baidu / Naver** | Essential when targets operate in Chinese or Korean language ecosystems. |

---

## 2. Core Search Operators (Dorking)

Stack operators to narrow results down to exact artifacts rather than broad keyword matches:

| Operator | Function | Example |
| :--- | :--- | :--- |
| `"..."` | Exact phrase match | `"Acme Logistics LLC" "Norfolk"` |
| `site:` | Restrict to domain, subdomain, or TLD | `site:*.example.com` or `site:.gov` |
| `filetype:` / `ext:` | Return specific file formats | `site:example.com filetype:pdf` |
| `intitle:` | Keyword must appear in page title | `intitle:"index of" "backup"` |
| `inurl:` | Keyword must appear in the URL | `inurl:admin OR inurl:portal` |
| `-` | Exclude noise or known false positives | `"John Smith" "cyber" -linkedin -pinterest` |
| `OR` | Match either term (use uppercase) | `("handle1" OR "handle2") site:github.com` |
| `before:` / `after:` | Filter by approximate publish date (Google) | `"target name" after:2024-01-01 before:2025-01-01` |

### Practical Query Patterns
* **Document Discovery:** `site:example.com (filetype:pdf OR filetype:docx OR filetype:xlsx)`: uncovers internal org charts, metadata-rich PDFs, and forgotten slide decks.
* **Subdomain Enumeration (Passive):** `site:example.com -site:www.example.com`: strips the main site to expose staging, mail, or partner portals.
* **Cross-Site Alias Hunt:** `"unique_username" -site:twitter.com -site:instagram.com`: strips noisy platforms to surface forums, pastes, and code repos.

---

## 3. Web Archives & Deleted Content

Targets scrub websites, edit bios, and delete incriminating pages constantly. Check historical snapshots before assuming data is gone:

* **Wayback Machine (Internet Archive):** Best for long-term historical timelines. Use the **URLs / Site Map** view or CDX index to uncover old paths, PDFs, and parameters no longer linked on the homepage.
* **archive.today (archive.ph / archive.is):** Captures JavaScript-heavy pages, social media threads, and dynamic layouts that Wayback often misses.
* **Common Crawl:** Massive petabyte-scale crawl archive useful for programmatic text and domain-level historical queries.

### Archiving OPSEC Rule
Submitting a target URL to a public archiver creates a publicly searchable record that someone was looking at that page on that date. For sensitive investigations, **capture locally first** (full-page PDF, MHTML, or SingleFile HTML) and hash the artifact instead of pushing it to a third-party public archive.
