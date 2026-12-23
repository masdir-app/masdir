# MAs dir Privacy Policy

**Product**: MAs dir  
**Contact**: masdir.app@gmail.com  
**Data Controller**: MA Studio  
**Last Updated**: 2026-12-23

---

## 1. Zero Telemetry Principle
MAs dir does **not** collect, log, or upload your file paths, file contents, search queries, favorites, or usage analytics to any remote server. There are no ad networks, tracking SDKs, or background crash uploaders.

## 2. Information Processed
Only the following data is stored locally or transmitted strictly when needed:
1. **Local Preferences**: Settings, tabs, and favorites are stored locally in `%AppData%\MAs dir\settings.json` and never leave your PC.
2. **Trial & License State (Local)**: Encrypted trial timestamps and license state are stored in HKCU Registry and `%LocalAppData%\MAs dir\` (`trial.dat`, `license.dat`).
3. **License Activation / Validation / Deactivation (HTTPS to `api.polar.sh`)**: Only when `PolarOrganizationId` is configured in a commercial build and you activate, validate, or deactivate a key, MAs dir transmits your license key (`key`), `organization_id`, `activation_id`, device label (`label`, e.g. `Windows PC (XXXXXX)` derived from the hash prefix), **a one-way SHA-256 device identifier (`meta.device_hash` computed from Windows `MachineGuid` + User `SID`, excluding computer name)**, and `meta.app` (`"MAs dir"`) to enforce the seat limit specified in your purchased license.
4. **Update Check (HTTPS GET)**: When `AppConfig.UpdateManifestUrl` is configured, MAs dir fetches `latest.json` over HTTPS-only requests/redirects using a `MAsDir/x.x.x.x` User-Agent header. GitHub receives your IP address as part of the connection.
5. **Local Integrations**:
   - **AI Bridge (MCP)**: Operates strictly over local user-scoped Named Pipe (`MAsDir_MCP_Pipe`) and local stdio (the connection mode `MAs dir.exe --mcp`, launched by your AI app) without outbound network connections.
   - **Browser Extension (`MAs dir Web Drop`)**: Required host permissions are limited strictly to **6 supported webmail providers** (`mail.google.com`, `mail.naver.com`, `mail.daum.net`, `mail.kakao.com`, `outlook.office.com`, `outlook.live.com` and their attachment CDNs) plus local loopback `127.0.0.1:47921`. Broad `https://*/*` access is configured strictly as an **optional permission (`optional_host_permissions`)** and becomes active only if explicitly granted by the user; downloaded attachments are sent solely to your local `127.0.0.1:47921` endpoint and never uploaded to third-party servers.

## 3. Payment Information
All checkout and billing data (payment methods, email, invoices) are handled directly by **Polar.sh** as Merchant of Record. The MAs dir desktop app never sees or stores payment credentials.

## 4. Processing by Third Parties & International Transfer
Data is transferred outside Korea as described below. The legal basis in each case is Article 28-8(1)(3) of the Personal Information Protection Act of Korea (processing or storage needed to conclude or perform a contract).

### 4-1. Polar (payments and licensing)

- **Recipient**: Polar Software, Inc. (privacy@polar.sh)
- **Countries**: the United States and other countries where Polar operates servers
- **Items**: license key, organization ID, activation ID, device label, device hash, app identifier
- **When and how**: sent over HTTPS when you activate, validate or deactivate a key
- **Purpose**: license issuing, verification and seat limits
- **Retention**: for the term of the license agreement and 3 years after it ends (longer if required by law)
- **Refusal**: you may choose not to register a key, or ask us by email to stop. Licensed features are then unavailable; the trial and free features still work.

### 4-2. Google (storage of email inquiries)

- **Recipient**: Google LLC (privacy: https://policies.google.com/privacy)
- **Countries**: the United States and other countries where Google has data centers
- **Items**: email address, message, attachments
- **When and how**: sent over the network when you exchange email with us
- **Purpose**: keeping inquiry, refund and deactivation email (Gmail)
- **Retention**: 3 years
- **Refusal**: do not email us; we then cannot handle your inquiry by email.

### 4-3. GitHub (update check)

- **Recipient**: GitHub, Inc. (privacy@github.com)
- **Country**: the United States
- **Items**: IP address, app version
- **When and how**: sent over HTTPS when the app checks for or downloads an update
- **Purpose**: checking for new versions and delivering the installer
- **Retention**: as set out in GitHub's privacy statement
- **Refusal**: turn off the automatic update check in the **Help** menu; you will then not be notified of new versions.

## 5. Email Inquiries
If you email us, we process your email address, message and attachments (such as error logs) to answer you, keep them for **3 years** as records of consumer inquiries and disputes, and then delete them permanently. The 3-year period follows Article 6 of the Enforcement Decree of the Act on the Consumer Protection in Electronic Commerce.

In the Polar seller dashboard we can also see buyer email addresses, orders and license status, which we use for sales administration, refunds and inquiries. Under the same Article, contract, withdrawal, payment and supply records are kept for **5 years**. Data kept under law is not used for other purposes; files are deleted so they cannot be recovered and printouts are shredded.

## 6. Retention & Deletion
Local files can be deleted at any time via the Uninstaller or by removing `%AppData%\MAs dir` and `%LocalAppData%\MAs dir`. You can release a PC via **Help → License → Deactivate this PC** or the Polar customer portal.

## 7. Security
HTTPS for all transfers, device information sent only as a hash, and seller account access limited to the Publisher.

## 8. Your Rights
You may ask to access, correct, delete or suspend processing of your personal data by emailing masdir.app@gmail.com. We will verify your identity before acting. A legal representative or an authorized agent may make the same requests. Please provide your own information accurately and do not use another person's.

## 9. Privacy Officer
MA Studio Privacy Officer (customer support), masdir.app@gmail.com

## 10. Changes
Changes and their effective date are announced through app updates and the distribution page.

- 2026-12-23: added third-party processing and international transfer, security, rights, privacy officer and email retention; Google and GitHub transfers, buyer data and legal retention basis.
