# SOC Alert Triage Report (Example)

> *Note: Illustrative example for reference only. Not a real incident or a solved TryHackMe alert.*

| Field | Details |
| :--- | :--- |
| **Alert Name / Rule** | Suspicious Encoded PowerShell Execution |
| **Ticket / Alert ID** | `SOC-2026-0412` |
| **Date & Time (UTC)** | `2026-12-27 08:15` |
| **Severity** | `High` |
| **Verdict** | `True Positive` |
| **Status** | `Escalated to Tier 2` |

---

## 1. Executive Summary
> Host `WKSTN-FIN-04` executed a Base64-encoded PowerShell command spawned by `WINWORD.EXE` under user `m.schmidt`. The decoded script attempted to download an executable from an external IP flagged as malicious on VirusTotal. Escalating to Tier 2 for immediate containment and forensic review.

---

## 2. Key Details (5 Ws)
- **Host / Endpoint:** `WKSTN-FIN-04 (10.10.24.18)`
- **User Account:** `CORP\m.schmidt (Standard User)`
- **Parent → Child Process:** `WINWORD.EXE → powershell.exe -enc ...`
- **Source → Destination:** `10.10.24.18 → 185.220.101.42:8080`

---

## 3. Timeline (UTC)
- `08:12:04` -> User opened `Invoice_2026.docm` from `Downloads`.
- `08:12:09` -> `WINWORD.EXE` spawned `powershell.exe` with an encoded command.
- `08:12:11` -> Outbound HTTP GET request attempted to `185.220.101.42/payload.exe`.

---

## 4. Indicators of Compromise (IOCs)
- **IP / URL:** `185.220.101.42` / `http://185.220.101.42:8080/payload.exe`
- **File Name & Path:** `C:\Users\m.schmidt\Downloads\Invoice_2026.docm`
- **File Hash (SHA-256):** `a1b2c3...` *(example hash)*

---

## 5. Containment & Recommendations
- **Actions Taken:** Decoded PowerShell payload, confirmed malicious IP reputation via VirusTotal (12/90 engines), checked SIEM for other hosts contacting `185.220.101.42` (none found).
- **Recommended Next Steps:** Isolate `WKSTN-FIN-04` via EDR, block `185.220.101.42` on the firewall, and reset `m.schmidt`'s password if credential access is suspected.
