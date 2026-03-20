# ShieldTier — SOC Browser

A purpose-built desktop browser for SOC analysts, incident responders, and threat hunters. Browse suspicious URLs in full sandbox isolation, analyze logs with MITRE ATT&CK detection, parse phishing emails, enrich IOCs, and generate investigation reports — all from one secure workspace.

![ShieldTier](https://img.shields.io/badge/version-2.0.0-blue) ![Platform](https://img.shields.io/badge/platform-macOS%20%7C%20Windows%20%7C%20Linux-lightgrey) ![License](https://img.shields.io/badge/license-Proprietary-red)

---

## Download

| Platform | Architecture | Download |
|----------|-------------|----------|
| **macOS** | Apple Silicon (M1/M2/M3/M4) | [ShieldTier-2.0.0-macos-arm64.dmg](releases/ShieldTier-2.0.0-macos-arm64.dmg) |
| **Windows** | x64 | Coming soon |
| **Linux** | x64 | Coming soon |

### macOS Installation

1. Download the `.dmg` file
2. Open the DMG and drag **ShieldTier** to your Applications folder
3. Launch ShieldTier from Applications
4. If macOS blocks the app: System Settings → Privacy & Security → click "Open Anyway"

---

## Features

### Sandboxed Browser
Navigate suspicious URLs in complete isolation. No cookies persist. No WebRTC leaks. Private IPs blocked. Every session is ephemeral.

### Log Analysis with MITRE ATT&CK Detection
Drop any log file and get instant analysis. The engine maps events against **30+ MITRE ATT&CK techniques** across the full kill chain.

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

### File Analysis
YARA rules (24 built-in), PE static analysis, entropy detection, cloud sandbox submission (VirusTotal, Hybrid Analysis, Joe Sandbox, Cuckoo).

### IOC Enrichment
One-click enrichment via VirusTotal, AbuseIPDB, AlienVault OTX, URLhaus, and WHOIS.

### Live Network Capture
Real-time HTTP/HTTPS capture with full HAR export.

### Windows Sandbox Integration (Windows only)
Submit suspicious files to Windows Sandbox for dynamic analysis with automated behavioral monitoring.

### Investigation Workspace
Per-case isolated sessions with full evidence export (HTML/JSON/ZIP).

### Encrypted Team Collaboration
P2P encrypted chat with XChaCha20-Poly1305 end-to-end encryption.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Browser Engine | CEF 145 (Chromium) |
| Native Code | C++20 |
| UI | React 19 + TypeScript + Tailwind CSS 4 |
| Packaging | DMG (macOS), MSI (Windows), AppImage (Linux) |

---

## System Requirements

| | Minimum | Recommended |
|---|---------|-------------|
| **macOS** | macOS 12+ | macOS 14+ |
| **Windows** | Windows 10 21H2+ | Windows 11 |
| **RAM** | 4 GB | 8 GB |
| **Storage** | 500 MB | 1 GB |

---

## Feedback & Support

- **Website**: [socbrowser.com](https://socbrowser.com)
- **Support**: support@socbrowser.com

Built-in feedback form available in Settings → About.

---

## License

ShieldTier is proprietary software. All rights reserved. Trial version available for evaluation.
