# Lab Architecture, VM Isolation & Network Hygiene

Never conduct OSINT from your personal host machine or daily-driver browser. One mistyped URL, tracking pixel, malicious PDF, or accidental login ties your real identity and home network directly to your target.

---

## 1. Match Your OPSEC to the Threat Tier

Over-engineering slows you down; under-engineering burns your investigation. Select your environment based on who is on the other side:

| Tier | Environment | Use Case |
| :--- | :--- | :--- |
| **Tier 1 (Baseline)** | Dedicated Linux VM + clean browser + VPN | Passive clearnet lookups, corporate registries, archives, routine due diligence. |
| **Tier 2 (Investigative)** | Hardened VM + compartmentalized browser profiles + research personas | Social media, Telegram, public forums, targets who check profile visitors or server logs. |
| **Tier 3 (Hostile)** | Disposable VM / Whonix Gateway + Workstation (Tor-enforced) | Dark-web forums, ransomware leak sites, active threat actors, untrusted files. |

---

## 2. Virtual Machine Isolation Rules

Spin up a dedicated Linux guest (Ubuntu, Linux Mint, or a clean minimal build) inside VirtualBox, VMware, or Qubes, and lock down host-to-guest bridges before touching a single target:

* **Disable Shared Clipboard & Drag-and-Drop:** Prevents accidental pasting of personal passwords or URLs into the guest and blocks clipboard-hijacking scripts inside the VM.
* **Disable Shared Folders by Default:** Do not mount your host filesystem directly. Transfer finished, sanitized notes out intentionally (or via a dedicated drop folder mounted only when offline).
* **Snapshot Discipline:** Take a clean **"Gold Baseline"** snapshot right after updating the OS and configuring tools. Revert to the baseline between investigations so cookies, cache, and artifacts never cross-contaminate cases.
* **No Personal Accounts:** Never log into your personal email, password manager, GitHub, or cloud storage inside a research VM.

---

## 3. Browser & Fingerprinting Hygiene

A browser reveals far more than an IP address (screen resolution, system fonts, WebRTC local IPs, timezone, language headers, and installed extensions).

* **Avoid the "Too Unique" Trap:** Installing 15 obscure anti-fingerprinting plugins often makes your browser *more* uniquely identifiable than a standard setup. Stick to a clean Firefox or Tor Browser profile with minimal, common privacy settings (`uBlock Origin`, strict tracking protection, WebRTC disabled).
* **Align Timezone & Locale:** If your VPN exits in Frankfurt while your browser reports `en-US` and `America/New_York`, automated anti-bot systems and observant targets will flag the mismatch immediately.
* **Separate Profiles per Case:** Keep distinct browser profiles (or Firefox Multi-Account Containers at a minimum) so tracking pixels and session tokens cannot bridge two unrelated targets.
* **Pre-Flight Check:** Before every session, verify your exit IP, DNS resolver, and WebRTC state to confirm zero host leakage.

---

## 4. Network Routing Basics

* **DNS Leaks:** Force DNS queries through your tunnel (VPN DNS or Tor `socks5h://`). Standard `socks5://` resolves DNS locally on your host ISP before tunneling the connection.
* **Kill Switch:** Enable an OS-level firewall rule or VPN kill switch so dropped tunnels never fail open to your residential IP.
* **Tor vs. VPN:** Commercial VPNs protect against casual IP attribution on clearnet sites that block Tor exit nodes. Tor provides stronger network-layer anonymity for hostile or `.onion` environments, though remember that Tor protects **transport**, not **behavior**. Logging into an identifiable account over Tor still burns you.
