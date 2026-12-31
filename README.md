# h4dh3s

**Incident Responder · SOC Analyst (L2) · Detection Engineering**

[Portfolio](https://h4dh3s.pages.dev/) · [X / Twitter (@unamedfts)](https://x.com/unamedfts) · [h4dh3s@gmail.com](mailto:h4dh3s@gmail.com)

---

### Focus

Hands-on incident response, threat hunting, and detection engineering across enterprise EDR, SIEM, cloud/Kubernetes, and identity telemetry. Outside production SOC operations, I reproduce full attack chains inside isolated labs to validate host/memory forensics artifacts and turn real TTPs into tested Sigma, YARA, and Wazuh detections.

- **Incident Response & DFIR:** End-to-end triage, scoping, timeline reconstruction, Windows/Linux host forensics (`$MFT`, `$UsnJrnl`, Prefetch, EVTX/Sysmon), volatile memory forensics (`Volatility 3`), and isolated-lab malware analysis (`FLARE-VM`).
- **Detection Engineering:** Detection-as-Code with CI validation (`Wazuh`, `Sigma`, `YARA`), CrowdStrike LogScale hunting, IBM QRadar rule auditing & SOAR playbooks, and zero-false-positive benchmarking.
- **Security Automation:** Custom triage engines, SIEM log pipelines, and context-preserving log sanitization tooling (`Python`, `PowerShell`, `Bash`, `Go`, `TypeScript`).

---

### Selected Public Work

| Project | Domain | Highlights |
| :--- | :--- | :--- |
| [**case-rainmeter-rust-rat-uacme59**](https://github.com/h4dh3s/case-rainmeter-rust-rat-uacme59) | DFIR & Malware RE | Rainmeter DLL side-loading -> `UACMe #59` -> `SYSTEM` BootTrigger task -> 2-stage `svchost.exe` injection -> custom x64 Rust RAT (`server_rs`), masked-ChaCha20 WebSocket C2 (`0x02072024`), 6 Sigma + 3 Suricata + 3 YARA (`0/3,555` Windows PE FP) |
| [**case-winos4-evernote-byovd**](https://github.com/h4dh3s/case-winos4-evernote-byovd) | DFIR & Malware RE | Evernote DLL side-loading in `.img` -> date-gated `Winos 4.0` / ValleyRAT (`2026-12-21`) -> `CMSTPLUA` UAC bypass -> dual BYOVD (`RCFlCtrl.sys` + `ardrv.sys`), Frida 17 RC4 extraction, 6 Sigma + 4 Suricata + 2 YARA (`0/46,162` Windows FP) |
| [**clickfix-framextv-legionloader-case-study**](https://github.com/h4dh3s/clickfix-framextv-legionloader-case-study) | DFIR Case Study | 13-phase sanitized investigation: `ClickFix` -> 7-stage loader -> `LegionLoader` + Chrome ABE bypass, `$MFT`/`$UsnJrnl`, live `malfind` Halo's Gate stub, `0/4,102` System32 YARA FP benchmark |
| [**case-xloader-invoice-campaign**](https://github.com/h4dh3s/case-xloader-invoice-campaign) | DFIR Case Study | Sanitized `TLP:CLEAR` phishing-to-in-memory `XLoader` investigation: 16-page formal IR PDF, 13 Chainsaw-replayed Sigma rules, 6 YARA rules, 165 defanged IOCs |
| [**wazuh-detections**](https://github.com/h4dh3s/wazuh-detections) | Detection-as-Code | Wazuh XML rules mapped to MITRE ATT&CK with Sigma equivalents, CI unit checks, false-positive & evasion notes, and lab validation tracking |
| [**finsec-detection-triage-engine**](https://github.com/h4dh3s/finsec-detection-triage-engine) | SOC Automation | Multi-layer SOC L2 triage & Detection-as-Code framework for financial environments (`Python`, `PowerShell`, `Bash`, `Wazuh`, `QRadar`, `Sigma`) |
| [**solarflare-k8s-criu-dfir-lab**](https://github.com/h4dh3s/solarflare-k8s-criu-dfir-lab) | Cloud-Native DFIR Lab | *SolarFlare* — Reproducible offline Kubernetes CRIU container checkpoint & JVM memory forensics lab with automated Python verifier (`verify_solarflare.py`) |
| [**porto-BT**](https://github.com/h4dh3s/porto-BT) | Portfolio | Editorial static Blue Team / DFIR portfolio built with Astro ([live site](https://h4dh3s.pages.dev/)) |

---

### Core Stack

- **EDR & SIEM:** CrowdStrike Falcon (LogScale), Wazuh, IBM QRadar, Sysmon, Trend Vision One, TippingPoint IPS, Microsoft Purview DLP
- **Forensics & Malware Analysis:** Volatility 3, FLARE-VM, Chainsaw, Hayabusa, EZ Tools / `$MFT` & `$UsnJrnl` analysis, x64dbg, Ghidra, YARA, Sigma
- **Scripting & Engineering:** Python, PowerShell, Bash, Go, TypeScript, GitHub Actions CI

---

> *All public case studies and labs are strictly sanitized (`TLP:CLEAR`) with no raw forensic evidence, client identifiers, or live malware binaries.*

