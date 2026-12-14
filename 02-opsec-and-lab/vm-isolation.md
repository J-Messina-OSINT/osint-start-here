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

* **Disable Shared Clipboard & Drag-and-Drop:** Prevents accidental pasting of personal passwords or URLs into the guest—
