# FlowLens v1.0.0

**FlowLens** (formerly *NetLens*) is a high-performance Windows network monitor, native Windows Filtering Platform (WFP) firewall manager, and security alert engine built in pure Rust — with zero third-party kernel driver dependencies (no Npcap/WinPcap required).

---

## Highlights

### Real-Time Traffic Monitor & Passive Sniffing
- **60 FPS GPU-Accelerated Graph**: Smooth scrolling area chart with Linear & Logarithmic scaling, hover crosshairs, live KPI strip, and **All / Apps / Traffic / Publishers** view modes.
- **4-Column Synchronized Breakdown**: Inspect **Apps**, **Hosts**, **Traffic Types**, and **Countries/Publishers** with optional LAN traffic exclusion.
- **Driverless Passive SNI & Media Awareness**: Captures live outbound **TLS `ClientHello` SNI**, **HTTP/3 QUIC `Initial` SNI**, plaintext **HTTP `Host:` headers**, **DNS**, and **WebRTC** flows via WinSock2 `SIO_RCVALL`. Integrates **WASAPI** active audio detection to keep actively playing streaming media pinned.
- **Process Attribution & Trust**: Resolves full executable paths, extracts PE icons, and verifies digital signatures via Windows Authenticode (`WinVerifyTrust`).
- **Historical Scrubbing & Forensics**: Multi-tier SQLite rollups (1s / 1m / 1h / 1d), idle-time shading, Pause & Snapshot, **Click-a-Spike** inspector, and a **Floating Mini-Graph** overlay.

### Native WFP Firewall
- **Direct Kernel Filtering**: Integrates directly with the Windows Filtering Platform (Base Filtering Engine) under a dedicated high-priority sublayer (`0xF000`) — no `netsh` shelling.
- **Default-Deny Inbound Protection**: Automatically blocks unsolicited inbound connections while allowing essential Windows system processes and explicitly permitted apps.
- **Instant Socket Termination**: Blocking an application immediately tears down its active TCP connections.
- **4 Operational Modes**: **Normal**, **Ask to Connect** (interactive prompt), **Lockdown** (whitelist-only), and **Block All** (kill-switch).
- **Network Profiles & Resilience**: **Home**, **Work**, **Public**, and **Custom** profiles with automatic network switching, JSON rule import/export, self-healing tamper guard, and one-click **Panic Restore**.

### Security Alerts, Threat Intel & Protect Posture
- **Protect Security Score (0–100)**: Deterministic posture score with hysteresis stabilization, 30-day trend sparkline, and **one-click remediation**.
- **16 Configurable Security Detectors**: Monitors new network apps, binary/signature tampering, internet connectivity transitions, DNS & proxy hijacking, `hosts` file integrity, ARP spoofing / gateway MAC changes, HMAC-SHA256 signed threat-intel blocklist hits, suspicious/backdoor ports, unsigned high-volume uploads, new destination countries, inbound RDP (TCP 3389), data caps, new LAN devices, unauthorized remote access, open/insecure Wi-Fi, and Wi-Fi SSID/BSSID changes (Evil Twin detection).
- **Anomaly Detection**: Per-app, per-hour-of-week EWMA + MAD statistical anomaly detection and sustained upload stream alerts.
- **Alerts Log & Snooze**: Fast searchable SQLite alert log, fade-animated native toast notifications, and timed/global snooze (with Critical alert bypass).

### LAN Network Scanner & Wi-Fi Awareness
- **Driverless LAN Discovery**: Concurrent ARP sweep (`SendARP`) enriched with **NetBIOS**, **SSDP/UPnP**, and **mDNS** probing, an embedded IEEE OUI vendor database, and 10-category device classification.
- **Device & Wi-Fi Monitoring**: Custom device naming, trust toggles, continuous ping latency monitor, IP/MAC change history, and live Wi-Fi encryption/BSSID monitoring.

### 100% Offline Interactive World Map
- Bundled Natural Earth vector geometry with zero external map tile requests.
- Natural Earth & Equirectangular projections, spatial clustering, animated great-circle arcs, country drill-down with direct **Block IP / Block App** actions, and an accessible table view.

### Usage Analytics, Privacy & Desktop Experience
- **Data Usage & Plans**: Multi-dimensional breakdowns, monthly billing-cycle quota tracking with burn-rate projections, configurable retention, and **CSV / JSON** exports.
- **Incognito Mode**: Service-side zero-write pipeline gate with timeline gap markers and retroactive **Forget History**.
- **Power-User & Accessible UI**: System tray with live throughput tooltip, `Ctrl+K` Command Palette, rebindable shortcuts, **8 built-in languages** (`en-US`, `de`, `es`, `fr`, `pt-BR`, `ru`, `zh-CN`, `ja`), Windows High Contrast & Reduced Motion support, AccessKit screen reader support, and WCAG 2.2 Level AA contrast.
- **Microsoft Store Licensing**: Freemium + Pro licensing via `Windows.Services.Store` with a Windows DPAPI-encrypted, HMAC-signed offline grace cache, plus **About** and **Upgrade** dialogs.
- **Headless CLI**: Full `flowlens-cli` suite for live terminal monitoring, usage queries, firewall control, security alerts, and service management.

---

## Editions (Free vs. Pro)

| Feature Area | FlowLens Free | FlowLens Pro |
| :--- | :--- | :--- |
| **Traffic Monitor** | 60 FPS graph, 4-column breakdown, SNI/QUIC & WASAPI detection, 5m / 3h / 24h history | + 1 Week / 1 Month / Custom ranges & Click-a-Spike inspector |
| **Usage & Exports** | Today & Yesterday, data plan tracking, 7-day retention | + Full date ranges, 30d–Unlimited retention, CSV & JSON export |
| **WFP Firewall** | Normal mode, per-app Allow/Block, default-deny inbound, Panic Restore | + Ask to Connect, Lockdown, Block All, Profiles & Auto-Switch, JSON backup/restore |
| **Alerts & Protect** | 3 core alerts, Protect 0–100 score | + All 16 security detectors, Alert Snooze, One-Click Remediation, 30-day trend |
| **World Map** | Accessible Countries table | + Offline interactive vector map, animated arcs, Block IP/App |
| **LAN Scanner** | Manual scans, device trust/rename/ping, Wi-Fi badge | + Background Auto-Scan, Continuous Ping Monitor, IP/MAC history |
| **Privacy & Extras** | System tray, themes, High Contrast, AccessKit, 8 languages | + Incognito Mode & Forget History, Floating Mini-Graph Overlay, Pro CLI |

---

## Installation

### Interactive Setup Wizard
Download and run **`FlowLens-Setup-v1.0.0-x64.exe`**. The self-contained installer installs the desktop application, CLI, GeoIP database, and registers `FlowLensService` under `LocalSystem` for native WFP enforcement.

### Silent / Unattended CLI
```powershell
# Silent install (prompts for UAC elevation if needed)
.\FlowLens-Setup-v1.0.0-x64.exe --silent

# Silent install to a custom directory and launch immediately
.\FlowLens-Setup-v1.0.0-x64.exe --silent --install-dir "C:\Program Files\FlowLens" --launch

# Silent uninstall (disarms WFP filters and removes FlowLensService)
.\FlowLens-Setup-v1.0.0-x64.exe --uninstall --silent

# Silent uninstall and purge historical database (C:\ProgramData\FlowLens)
.\FlowLens-Setup-v1.0.0-x64.exe --uninstall --silent --purge-data
```

---

## System Requirements
- **OS**: Windows 10 or Windows 11 (64-bit / x64)
- **Privileges**: Administrator privileges required to install/run `FlowLensService` for kernel-level WFP firewall blocking and passive SNI sniffing.

---

## Release Artifact & Verification

| File | Size | SHA-256 |
| :--- | :--- | :--- |
| `FlowLens-Setup-v1.0.0-x64.exe` | 49.0 MB (`51,391,488` bytes) | `85EC9EEEB5ADB0B5F306ACCA2855D064E3953907EC4CE38F64055B634140F4F5` |

Verify in PowerShell:
```powershell
Get-FileHash .\FlowLens-Setup-v1.0.0-x64.exe -Algorithm SHA256
```