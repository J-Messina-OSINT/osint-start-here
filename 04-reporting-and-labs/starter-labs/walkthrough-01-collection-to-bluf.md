# Walkthrough 01: End-to-End Passive Collection to BLUF

This annotated walkthrough demonstrates **what to look for**, **how to pivot and preserve artifacts**, and **how to write the final judgment** from start to finish. All identifiers are synthetic (RFC 2606 / RFC 5737).

---

## Step 1: Define the PIR & Stop Condition

* **PIR:** Identify the technical footprint, operational ownership signals, and credibility of `vanguard-maritime.example` ahead of a vendor review.
* **Scope:** Strictly passive OSINT (search engines, CT logs, RDAP, archives, public PDFs). Zero active scanning or direct contact.
* **Stop Condition:** Confirm corporate registration, domain age, and executive provenance, or identify hard contradictions.

---

## Step 2: Run Initial Dorks & Log What Stands Out

| # | Query / Lookup | Observed Result | Why It Matters (Analyst Note) |
| :---: | :--- | :--- | :--- |
| 1 | `site:vanguard-maritime.example filetype:pdf` | Found `capabilities_2026.pdf` | Always inspect public PDFs; they frequently retain author names and internal paths. |
| 2 | `exiftool raw/capabilities_2026.pdf` | `Author: d_koval`, `Creator: LibreOffice`, `Date: 2026-10-19+03:00` | **High-value pivot:** New handle (`d_koval`) plus a `UTC+3` creation offset despite the site claiming headquarters in Houston, TX (`UTC-5`). |
| 3 | `crt.sh` query for `%.vanguard-maritime.example` | First cert issued `2026-10-18`; SAN lists `portal.vanguard-maritime.example` | Domain infrastructure is under 60 days old; secondary `portal.` subdomain warrants passive review. |
| 4 | `"d_koval" (site:github.com OR site:t.me)` | Public GitHub repo owned by `d_koval` with `.patch` commit email `dkoval.ops@mail.example` | **Corroborating selector:** Same handle linked to web-template scripts matching the layout of `vanguard-maritime.example`. |
| 5 | Texas Secretary of State public entity search | Zero filings for `"Vanguard Maritime Group LLC"` | **Hard contradiction** against the site's claim of Texas incorporation since 2018. |

---

## Step 3: Preserve Chain of Custody

Every artifact is saved into `raw/`, hashed, and logged before analysis begins:

```text
SRC-01 | 2026-12-14T15:02Z | raw/capabilities_2026.pdf | SHA-256: 4f9a2c... | Grade: B2
SRC-02 | 2026-12-14T15:06Z | raw/crt_sh_export.json    | SHA-256: 8b1e77... | Grade: A1
SRC-03 | 2026-12-14T15:11Z | raw/tx_sos_search.pdf     | SHA-256: 19cd04... | Grade: A1
SRC-04 | 2026-12-14T15:18Z | raw/github_commit.patch   | SHA-256: e77a31... | Grade: B2
```

---

## Step 4: Separate Fact from Inference & Write the BLUF

Notice what the analyst **does not** claim: a `+03:00` PDF timezone offset alone does *not* prove malicious intent or state affiliation (contractors work globally). The assessment rests on the convergence of authoritative contradictions.

> **BLUF:** We assess with **High Confidence** that `vanguard-maritime.example` is **very likely** an unverified or newly fabricated front rather than a Texas-incorporated maritime firm operating since 2018. Authoritative state filings show no entity under the claimed name (`SRC-03`), Certificate Transparency logs show the domain's first SSL certificate was issued less than two months ago (`SRC-02`), and metadata from the site's own capabilities brochure ties creation to an external developer profile (`d_koval`) operating on a `UTC+3` offset (`SRC-01`, `SRC-04`). Do not onboard the vendor without independent corporate registration, bank verification, and in-person/registry-verified contact confirmation.
