# Local Network & Router Hardening

VM isolation protects your host OS, but your home router is the perimeter every packet crosses. Harden your local network before running research VMs or lab tools.

---

## 1. Router Baseline Checklist

* **Change Default Credentials:** Replace the factory admin username/password with a unique, randomly generated passphrase stored in a local password manager.
* **Update Firmware:** Patch router firmware immediately and check quarterly for end-of-life (EOL) hardware that no longer receives security updates.
* **Disable High-Risk Services:**
  * Turn **OFF WPS** (Wi-Fi Protected Setup).
  * Turn **OFF UPnP** (Universal Plug and Play) so compromised devices cannot silently open inbound ports.
  * Turn **OFF Remote WAN Administration**; router management should only be reachable from your local LAN.
* **Wi-Fi Encryption:** Enforce **WPA3-Personal** (or WPA2-AES / CCMP minimum). Disable legacy WEP, WPA/TKIP, and open guest access.

---

## 2. Network Segmentation

Flat home networks let one compromised IoT camera or research VM probe every laptop on your LAN. Split traffic into three tiers:

| Segment | Devices | Access Rules |
| :--- | :--- | :--- |
| **Primary LAN** | Personal laptops, workstations, NAS | Standard internet access; administrative access to router. |
| **IoT / Guest VLAN (or Guest SSID)** | Smart TVs, cameras, printers, visitor phones | Internet-only (`Client Isolation` enabled); **blocked** from reaching Primary LAN. |
| **Research / Lab VM** | OSINT VMs | NAT mode (not Bridged) + dedicated VPN kill switch or Tor gateway so the VM cannot enumerate local LAN hosts. |

---

## 3. DNS & Traffic Hygiene

* **Encrypted DNS:** Point your router (or local resolver) to a DNS-over-HTTPS (DoH) or DNS-over-TLS (DoT) upstream so your ISP does not log plaintext lookups.
* **Local DNS Filtering:** Running **Pi-hole** or **AdGuard Home** on a dedicated device blocks tracking pixels, malvertising, and telemetry across the entire LAN.
* **Periodic Client Audit:** Review your router's DHCP lease table monthly and flag or block unfamiliar MAC addresses.

---

## 4. Network OPSEC Guardrails

* **Never Commit Local Metadata:** Keep router models, firmware screenshots, internal IP ranges, MAC addresses, and ISP details out of public GitHub repositories and screenshots.
* **Separate Lab Tunneling:** Run your VPN or Tor client *inside* the research VM (or via a dedicated gateway VM like Whonix) rather than relying solely on a router-wide VPN shared with personal accounts.
