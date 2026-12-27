# SOC Alert Triage & Investigation Reports

This folder contains structured SOC Tier 1 alert triage and escalation reports based on hands-on simulations from the **TryHackMe SOC Simulator**.

Each report follows a standardized workflow:
- **Executive Summary**
- **Key Details (5 Ws)**
- **Timeline (UTC)**
- **Indicators of Compromise (IOCs)**
- **Containment & Escalation Recommendations**

> *Note: All alerts, hostnames, IP addresses, and artifacts in this repository originate from isolated training simulations on TryHackMe.*

## Solved Alerts Index


| Date | Alert | Verdict | Severity | Report |
| :--- | :--- | :--- | :--- | :--- |
| `2026-12-27` | Access to Blacklisted External URL Blocked by Firewall (`8816`) | `True Positive` | `High` | [View Report](./Alerts-in-Sentinel/Access-to-Blacklisted-External-URL-Blocked-by-Firewall.md) |
| `2026-12-27` | Inbound Email Containing Suspicious External Link (`8814`) | `False Positive` | `Medium` | [View Report](./Alerts-in-Sentinel/Inbound-Email-Containing-Suspicious-External-Link.md) |
| `2026-12-27` | Inbound Email Containing Suspicious External Link Link ID 8815 (`8815`) | `True Positive` | `Medium` | [View Report](./Alerts-in-Sentinel/Inbound-Email-Containing-Suspicious-External-Link-ID:-8815.md) |
| `2026-12-27` | Inbound Email Containing Suspicious External Link (`8817`) | `True Positive` | `Medium` | [View Report](./Alerts-in-Sentinel/Inbound-Email-Containing-Suspicious-External-Link-ID:-8817.md) |


## Templates
- [SOC Alert Report Template](./Templates/SOC-Alert-Report-Template.md)
