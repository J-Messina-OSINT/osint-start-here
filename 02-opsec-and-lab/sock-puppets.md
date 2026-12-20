# Research Personas (Sock Puppets)

A research persona (sock puppet) is a fabricated, compartmentalized account used to view platforms that require authentication (such as social media, messaging apps, and closed forums) without exposing the analyst.

> **Rule Zero:** Do not use a sock puppet if passive, unauthenticated collection can answer the requirement. Every account you create increases your operational surface area.

---

## 1. The Five Laws of Compartmentalization

One shared selector collapses the entire persona. Maintain strict separation across five layers:

1. **Identity & Credentials:** Unique name, username, birthday, and randomly generated password stored in a dedicated, encrypted password vault (e.g., KeePassXC) separate from your personal vault.
2. **Email & Phone:** Dedicated email provider and virtual/prepaid SIM; never link your personal phone number, recovery email, or backup 2FA app.
3. **Device & Browser:** Dedicated VM snapshot or isolated browser profile tied exclusively to that persona.
4. **Network & Geolocation:** Consistent VPN region or exit profile matching the persona's stated location and timezone.
5. **Behavior & Writing Style:** Never reuse personal idioms, favorite phrasing, capitalization quirks, or active hours if the persona interacts with targets.

---

## 2. Building a Credible Legend

Platforms aggressively detect fresh throwaway accounts, and savvy targets spot empty profiles immediately.

* **Keep It Boring:** Overly elaborate backstories create contradictions you will forget under pressure. Build a low-profile, plausible everyday identity with 2–3 mundane interests relevant to the ecosystem you are observing.
* **Avatar Discipline:**
  * Never steal photos of real living people (unethical and instantly caught by reverse image search).
  * Watch for obvious AI-generated face artifacts (misaligned eyes, melted backgrounds, identical gaze centering).
  * On forums, Telegram, and hobby communities, non-human avatars (landscapes, pets, gear, abstract graphics) often blend in far better than stock-looking portraits.
* **Age & Warm Up Organically:** Register accounts well ahead of operational need. Follow ordinary public pages, scroll passively, and establish normal baseline activity before ever searching for a live target.
* **Strip Metadata:** Scrub EXIF data from any image you upload to a profile so camera models, GPS coordinates, or editing software never leak.

---

## 3. Passive Observation vs. Active Engagement

| Mode | Scope | Risk Profile |
| :--- | :--- | :--- |
| **Passive (Default)** | Viewing public/login-walled profiles, reading open groups, archiving posts | Low: avoid liking, commenting, friending, or triggering "viewed your profile" notifications (e.g., LinkedIn, TikTok). |
| **Active (HUMINT)** | Direct messaging, joining vetted private groups, eliciting information | High: requires explicit authorization, legal review, hardened legend, and strict deception/escalation protocols. |

---

## 4. Burn & Lifecycle Management

Treat every sock puppet as **disposable infrastructure**:

* **Document Everything:** Keep a local encrypted ledger recording creation date, email, phone/SIM, platform handles, VM snapshot name, and which investigations the persona touched.
* **Never Cross-Pollinate:** Do not use the same persona across unrelated hostile targets; if Target A identifies the account, they can map your interest in Target B.
* **Retire Cleanly:** If a platform demands government ID verification, locks the account, or a target becomes suspicious, **burn the persona immediately**. Do not argue with support or try to salvage it; wipe the session and spin up fresh infrastructure.
