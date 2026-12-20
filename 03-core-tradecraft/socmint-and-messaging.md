# SOCMINT & Messaging Ecosystems

Social Media Intelligence (SOCMINT) and messaging platforms provide high-velocity human intelligence, but they also introduce the highest risk of platform detection, disinformation, and analyst exposure.

---

## 1. The Four Analytical Layers of a Profile

Do not stop at reading posts. Extract value across four dimensions:

1. **Content:** Stated claims, uploaded media, shared links, recurring narratives, and language/dialect markers.
2. **Network (Graph):** Who interacts consistently (replies, reposts, mutual follows, tagged photos). A target's inner circle often has weaker OPSEC than the target itself.
3. **Temporal Patterns:** Plot posting timestamps in UTC over weeks to estimate sleep cycles, working hours, and probable timezone. Watch for sudden shifts that indicate travel or multiple operators sharing one account.
4. **Operational Artifacts:** Cross-posted handles, linked donation/crypto addresses, watermarked apps, and screenshots showing system language, carrier names, or browser bookmarks.

---

## 2. Platform Friction & Passive Hygiene

* **Notification Traps:** Platforms like LinkedIn, TikTok, and certain story viewers notify users when an account views their profile. Never inspect targets while logged into a personal account, and verify privacy/anonymous-viewing settings before using a research persona.
* **Ephemeral Content:** Stories, statuses, and edited posts disappear within hours. Capture full context (username, UTC timestamp, caption, and raw media) immediately rather than bookmarking links.
* **Algorithmic Contamination:** Interacting with or lingering on target content trains recommendation engines and can trigger "People You May Know" cross-suggestions if your persona or device is not properly compartmentalized.

---

## 3. Messaging Platforms (Telegram & Group Ecosystems)

Modern threat actors, conflict observers, and gray-zone communities rely heavily on messaging ecosystems rather than traditional websites.

### Telegram Tradecraft Fundamentals
* **Immutable Numeric IDs:** Users and channels can change display names and `@usernames` at will, but their underlying **numeric Telegram ID** remains permanent. Always log the numeric ID alongside the handle.
* **Forwarded Message Trails:** Forwarded posts often retain links back to the original source channel or user ID (unless the sender disabled forward privacy), exposing cross-channel amplification networks.
* **Public Channels vs. Supergroups:** Channels are one-to-many broadcasts; linked discussion groups are where members reveal opinions, linked profiles, and operational slip-ups.
* **Cross-Channel Overlap:** Tracking which accounts appear across multiple thematic groups, or which channels copy-paste identical messages within minutes of each other, maps coordinated networks.

### Discord & Niche Forums
* Document **invite codes**, **server IDs**, **user IDs**, and **role hierarchies**.
* Preserve thread URLs and message IDs alongside raw exports; users frequently delete accounts or scrub chat history after an incident, leaving only quoted replies behind.

---

## 4. Verification Against Astroturfing & Deception

High follower counts, viral reposts, and dramatic first-person claims are trivially manufactured. Before trusting social or messaging data:
* Check **account age** against sudden spikes in topic focus (dormant accounts suddenly pivoting to a breaking event signal purchased or repurposed infrastructure).
* Cross-check claims against **independent off-platform sources** (local news, flight/maritime trackers, satellite imagery, or official filings).
