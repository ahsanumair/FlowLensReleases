Privacy Policy for FlowLens

Effective Date: December 8, 2026
Publisher: One Direct Systems
Application: FlowLens (Windows)

1. Overview

One Direct Systems ("we," "us," or "our") respects your privacy. FlowLens is a local-first Windows network monitor and firewall application designed to give you visibility into your device's network activity without collecting or transmitting your personal data to us.

We do not collect, sell, rent, or share your personal information, browsing history, or network traffic data.

2. Information Processed Locally on Your Device

To provide network monitoring, firewall protection, and security alerting, FlowLens inspects and processes the following technical information strictly on your local Windows device:

Application names, executable paths, and active network connections (IP addresses, ports, protocols, and transfer volumes).
Domain names / hostnames (such as DNS/SNI metadata) associated with local network connections.
Local area network (LAN) device information (local IP addresses, MAC addresses, and hardware vendor names via offline OUI lookup).
Firewall rules, network profile settings, and security/anomaly alerts.

All of this data is stored exclusively on your device in a local SQLite database (C:\ProgramData\FlowLens). It is never uploaded to One Direct Systems servers.

3. Zero Telemetry and Zero Tracking

FlowLens does not include third-party analytics SDKs, advertising frameworks, crash-reporting trackers, or behavioral profiling. We do not collect usage metrics, hardware identifiers, or advertising IDs.

4. Network Communications & Third-Party Services

While FlowLens operates local-first and offline (including its bundled offline World Map and local GeoIP/ASN lookups), limited external network communications may occur in the following cases:

Microsoft Store Purchases & Licensing: If you install FlowLens from the Microsoft Store or purchase optional FlowLens Pro add-ons (Lifetime one-time purchase or Annual subscription), FlowLens communicates with Microsoft Store services (Windows.Services.Store) to verify your license and process in-app purchases. All billing, payment, and account information is handled solely by Microsoft in accordance with the Microsoft Privacy Statement. One Direct Systems does not receive or store your payment details or Microsoft account credentials. To support offline use, a locally encrypted license receipt (protected via Windows DPAPI) is cached on your device at %LOCALAPPDATA%\FlowLens\license_cache.json.
GeoIP Database Initialization: IP-to-country and ASN lookups run locally on your device. If the local MaxMind GeoLite2 database files are not present on disk, FlowLens may perform a one-time download of the database files to C:\ProgramData\FlowLens so subsequent lookups remain offline. Individual IP addresses from your traffic are never sent to external GeoIP APIs.
Optional Update Checks (Standalone Editions): On non-Store installations, if update checks are enabled, FlowLens sends only the application version, operating system platform, and release channel—never machine identifiers or cookies. Microsoft Store editions receive updates directly through the Microsoft Store.
User-Configured Remote Monitoring (FlowLens Pro): If you explicitly enable encrypted QUIC remote monitoring to view another computer you own, traffic metadata is transmitted directly between your configured devices over encrypted QUIC/TLS and never passes through One Direct Systems servers.
5. Data Retention and Your Controls

You have full control over all locally stored data:

Incognito Mode: Pause all database recording at any time using the service-side zero-write gate.
Forget History & Retention Settings: Retroactively delete recent network history or configure automatic retention pruning inside FlowLens settings.
Complete Removal: Uninstalling FlowLens and deleting C:\ProgramData\FlowLens and %LOCALAPPDATA%\FlowLens permanently removes all locally stored traffic logs, settings, and cached license data.
6. Children's Privacy

FlowLens is a general-purpose system utility and does not knowingly collect any personal information from children under 13 (or the applicable age of digital consent in your jurisdiction).

7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time to reflect changes in the application or legal requirements. Any updates will be posted at this URL with a revised Effective Date.