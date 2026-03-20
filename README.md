# ShieldTier — SOC Browser

A purpose-built desktop browser for SOC analysts, incident responders, and threat hunters. Browse suspicious URLs in full sandbox isolation, analyze logs with MITRE ATT&CK detection, parse phishing emails, enrich IOCs, and generate investigation reports — all from one secure workspace.

![ShieldTier](https://img.shields.io/badge/version-2.0.0-blue) ![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey) ![License](https://img.shields.io/badge/license-Proprietary-red)

---

## Download

| Platform | Architecture | Download |
|----------|-------------|----------|
| **Windows** | x64 | [ShieldTier-2.0.0-windows-x64-setup.msi](releases/ShieldTier-2.0.0-windows-x64-setup.msi) |
| **macOS** | Apple Silicon (M1/M2/M3/M4) | Coming soon |
| **Linux** | x64 | Coming soon |

### Windows Installation

1. Download the `.msi` file
2. Double-click to install (requires admin)
3. Launch **ShieldTier** from Desktop shortcut or Start Menu
4. Enter your analyst name on first run

### Requirements
- Windows 10/11 Pro, Enterprise, or Education
- **Windows Sandbox** (optional — for VM dynamic analysis)
  - Enable via: Settings → Apps → Optional Features → More Windows Features → Windows Sandbox

---

## Features

### Sandboxed Browser
Navigate suspicious URLs in complete isolation. No cookies persist. No WebRTC leaks. Private IPs blocked. Every session is ephemeral.

### VM Dynamic Analysis (Windows Sandbox)
Execute malware samples in isolated Windows Sandbox VMs. The agent monitors process creation, file drops, registry modifications, and service installations — all reported back to ShieldTier with MITRE ATT&CK scoring.

### Log Analysis with MITRE ATT&CK Detection
Drop any log file and get instant analysis. The engine maps events against **28+ MITRE ATT&CK techniques** across the full kill chain.

**Supported formats:** Syslog, Windows EVTX, Microsoft Defender CSV, CEF, JSON/NDJSON, Apache/Nginx, W3C IIS, XML

**Detection coverage:**
- **Credential Access** — Brute force (T1110), credential dumping (T1003), Kerberoasting
- **Execution** — Encoded PowerShell (T1059.001), LOLBin abuse (T1218)
- **Persistence** — Scheduled tasks (T1053), registry Run keys (T1547), service creation (T1543)
- **Lateral Movement** — PsExec/WinRM (T1021), pass-the-hash
- **Defense Evasion** — Log clearing (T1070), security tool tampering (T1562), masquerading (T1036)
- **Discovery** — System/account/network/process enumeration (T1082, T1087, T1018, T1049, T1057)
- **Impact** — Ransomware indicators (T1486), shadow copy deletion
- **Command & Control** — DNS tunneling (T1071.004), remote downloads (T1105)
- **Account Manipulation** — User creation (T1136), group membership changes (T1098)

### Email Forensics
Parse EML files, inspect headers, check SPF/DKIM/DMARC authentication, score phishing probability, and extract IOCs.

**Phishing detection:**
- Microsoft SCL header scoring
- Display name brand impersonation (27+ brands)
- Typosquat domain detection
- DMARC bestguesspass detection
- Suspicious URL domain patterns
- Hex-encoded URL obfuscation

### File Analysis
Upload and scan files with **55 YARA rules**, PE import pattern analysis (21 suspicious patterns), entropy scoring, and security feature checks.

**YARA detection categories:**
- Ransomware, Trojans/RATs, Credential Stealers
- Droppers/Downloaders, Persistence mechanisms
- Rootkit/Evasion, Cryptominers, Webshells
- Exploit kits, Document malware, Obfuscation

### IOC Enrichment
Enrich file hashes, IPs, domains, and URLs against threat intelligence feeds.

### Network Capture
Full request/response capture with HAR export. Inspect headers, cookies, form data, and response bodies.

### Encrypted Chat (ShieldCrypt)
End-to-end encrypted messaging between analysts using X25519 + XChaCha20-Poly1305.

### Investigation Reports
Export findings as HTML, JSON, or ZIP — complete with MITRE ATT&CK mappings, IOC tables, and threat scores.

---

## Tech Stack

- **CEF** (Chromium Embedded Framework) — native browser engine
- **C++ analysis engine** — YARA, PE analysis, shellcode detection, email parsing
- **React** renderer UI with dark SOC theme
- **Windows Sandbox** integration for dynamic malware analysis

---

## License

Proprietary. © 2024-2026 ShieldTier. All rights reserved.
