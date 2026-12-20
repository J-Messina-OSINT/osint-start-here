# Plug-and-Play Search & Dorking Playbook

Replace bracketed placeholders (`[target]`, `[domain.example]`, `[handle]`) with your actual selectors. Run queries across **Google, Bing, and Yandex**; each indexes different files and de-indexes different pages.

> **Passive Boundary:** Discovering an indexed file via a search engine is passive observation. Exploiting an exposed portal, logging in with found credentials, or downloading private customer dumps crosses out of legal OSINT.

---

## 1. Organization & Document Discovery

```text
# Find PDFs, spreadsheets, and slide decks hosted on a target domain
site:[domain.example] (filetype:pdf OR filetype:docx OR filetype:xlsx OR filetype:pptx)

# Surface non-www subdomains passively (staging, portals, mail, dev)
site:[domain.example] -site:www.[domain.example]

# Find mentions of an organization excluding its own site and noisy aggregators
"[Organization Name]" -site:[domain.example] -site:linkedin.com -site:facebook.com

# Restrict reporting to a specific timeline (Google)
"[Organization Name]" "[keyword]" after:2024-01-01 before:2026-01-01

# Locate open directory listings indexed publicly
site:[domain.example] intitle:"index of"
```

---

## 2. Identity, Username & Contact Pivots

```text
# Cross-platform username hunt (strip high-noise platforms to find forums/pastes)
"[unique_handle]" -site:instagram.com -site:tiktok.com -site:pinterest.com

# Check multiple handle mutations simultaneously
("[handle]" OR "[handle_alt]" OR "[handle94]") (site:github.com OR site:reddit.com OR site:t.me)

# Search exact email or email prefix across documents and code
"[user@domain.example]" OR ("[email_prefix]" "[Organization Name]")

# Public Telegram web preview search (passive, no login required)
site:t.me/s/ "[keyword or handle]"

# Public paste sites and code repositories
(site:pastebin.com OR site:github.com OR site:gist.github.com) "[domain.example OR handle]"
```

---

## 3. Infrastructure, Archives & Metadata Pivots

| Source | Plug-and-Play Lookup / Query | What to Look For |
| :--- | :--- | :--- |
| **Certificate Transparency (`crt.sh`)** | `%.domain.example` | Unlisted subdomains (`vpn.`, `admin.`, `mail.`), SAN co-hosted domains, and first-seen certificate timestamps. |
| **Wayback Machine CDX** | `https://web.archive.org/cdx/search/cdx?url=*.[domain.example]/*` | Deleted URLs, old PDF paths, legacy staff bios, and historical privacy policies. |
| **GitHub Commit Metadata** | Append `.patch` to any public GitHub commit URL | Author name and commit email address exposed in raw Git headers. |
| **Bing IP Co-Hosting** | `ip:[198.51.100.10]` | Other domains pointing to the same IP *(verify it is not a shared CDN/VPS before linking)*. |
| **Document Metadata (`exiftool`)** | `exiftool target_file.pdf` | Author username, software version, creation timezone, and internal file paths. |

---

## 4. What to Look For & How to Collect

When a query returns a hit, follow this four-step capture discipline:

1. **Extract New Selectors:** Pull every email, username, phone number, domain, PDF author name, and numeric ID into your pivot log (`source-matrix-template.md`).
2. **Capture Locally First:** Save a full-page PDF/SingleFile HTML or download the raw public PDF into a read-only `raw/` directory before clicking deeper.
3. **Log UTC & Hash Immediately:** Record the exact URL, ISO-8601 UTC timestamp, and SHA-256 hash:
   * **PowerShell:** `Get-FileHash .\raw\artifact.pdf -Algorithm SHA256`
   * **Linux:** `sha256sum raw/artifact.pdf`
   * **macOS:** `shasum -a 256 raw/artifact.pdf`
4. **Corroborate Before Attributing:** Never link two assets off a single search hit. Require at least two independent corroborating signals (e.g., matching handle + shared domain/avatar/timezone signature).
