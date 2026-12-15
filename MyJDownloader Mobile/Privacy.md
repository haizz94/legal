# Privacy Policy — MyJDownloader Mobile

**Last updated:** December 15, 2026  
**App Name:** MyJDownloader Mobile  
**Android Application ID:** `de.haizz4194.myjdownloader.mobile`

MyJDownloader Mobile is an unofficial third-party remote-control client for JDownloader 2 on Android. It is not affiliated with, sponsored by, or endorsed by AppWork GmbH.

---

## 1. Summary & Key Privacy Principles

- **No developer-operated servers:** The developer does not operate any backend servers and does **not** collect, store, sell, rent, or share your personal data.
- **No tracking or advertising:** The app contains **no** analytics SDKs, **no** advertising or tracking SDKs, **no** crash-reporting SDKs, and **no** cloud push notification services (such as Firebase Cloud Messaging / FCM).
- **Direct communication with your JDownloader 2 instance:** All account authentication, device discovery, and remote-control actions occur strictly between your Android device, the official MyJDownloader service (`https://api.jdownloader.org`), and your own JDownloader 2 instance.

---

## 2. Data Controller & Contact Information

- **Controller / Developer:** `Hasseldev`
- **Address:** `Buchenkamp 1, 31553 Auhagen, Germany`
- **Email:** `hasseldev94@gmail.com`


---

## 3. Data Processed by the App

Because this app acts as a remote-control client, it processes only the data required to connect to your MyJDownloader account and control your JDownloader 2 installation.

### 3.1 MyJDownloader Account & Session Data
When you sign in, you enter your MyJDownloader email address and password:
- Your **plaintext password is never transmitted in plaintext** over the network and is **never saved to disk**.
- Locally on your device, the app derives 32-byte cryptographic secrets (`server` and `device` domains via SHA-256) and rotating session, regain, and encryption tokens according to the MyJDownloader protocol.
- Your normalized (lowercase) email address, the client application identifier (`jd_avalonia`), and HMAC-SHA256-signed requests are sent exclusively to `https://api.jdownloader.org` (operated by AppWork GmbH) over **enforced HTTPS** (`cleartextTrafficPermitted="false"` for `jdownloader.org`) to authenticate (`/my/connect`, `/my/reconnect`, `/my/disconnect`), list your connected devices (`/my/listdevices`), and relay encrypted device commands.

### 3.2 Direct-to-LAN / Direct Connection
- When **Prefer direct connection** is enabled (default; configurable in *Settings*), the app queries your JDownloader instance for direct connection endpoints (`/device/getDirectConnectionInfos`) and attempts to connect directly over your local or wide-area network (`http://<ip>:<port>`), automatically falling back to `https://api.jdownloader.org` if unreachable.
- Over both direct and relay connections, all device RPC payloads remain **end-to-end encrypted with AES-128-CBC** using your device encryption token.

### 3.3 Downloads, Linkgrabber, Shared Links, Container Files & Hoster Accounts
- **Links and shared text:** URLs and text you enter manually, paste, or share to the app via the Android Share Sheet (`ACTION_SEND`, `text/plain`) are held locally until you submit them to your JDownloader 2 Linkgrabber.
- **Container files:** If you choose to upload a link container (`.dlc`, `.ccf`, `.rsdf`, `.crawljob`), the file is read via the Android system file picker solely upon your explicit action and sent encrypted to your JDownloader 2 instance.
- **Package & configuration data:** Optional extraction/download passwords, destination folder paths, download queue/package metadata, and JDownloader settings are displayed and updated directly via your JDownloader 2 instance.
- **Third-party file-hoster accounts:** If you add or manage premium/hoster accounts (hoster name, username, password) in *Settings*, those credentials are transmitted AES-128-CBC encrypted directly to your JDownloader 2 instance and are **never stored locally** by this app.

### 3.4 Captchas & Interactive Dialogs
- Text and click captcha images, answers/coordinates, and interactive prompts are exchanged encrypted with your JDownloader 2 instance.
- For browser-based captchas (such as reCAPTCHA, hCaptcha, Cloudflare Turnstile, or interactive challenges), tapping **Open in browser** opens the external challenge URL in your device's web browser. Any data processed there is governed by the respective website or captcha provider's privacy policy.

### 3.5 Clipboard Access
- The app includes an optional **Clipboard URL detection banner** (enabled by default; can be turned off at any time in *Settings*). When signed in, it checks clipboard text locally on-device to detect URLs you may want to add to JDownloader.
- Clipboard read/write access is also used when you explicitly tap *Paste* or copy a package/download link.
- Clipboard contents remain **strictly local on your device** and are never transmitted anywhere unless you explicitly choose to submit the detected links.

### 3.6 Local Notifications & Polling
- All notifications (such as download completed, all downloads completed, download errors, captchas, dialogs, connection issues, account issues, and JDownloader updates) are generated **locally on your Android device** by polling your JDownloader 2 instance at your configured foreground and optional background intervals.
- No device push tokens or external push-messaging servers are used.

### 3.7 Demo Mode
- Choosing **Try interactive demo mode** runs the app completely offline using built-in synthetic sample data. No network connections are made and no account credentials are used.

### 3.8 Click'n'Load Local Server
- When **Click'n'Load** is enabled (enabled by default; can be disabled at any time in the *Click'n'Load* tab or via the ongoing notification's *Stop* action), the app runs an embedded local HTTP server (default port `9666`, listening on loopback `127.0.0.1` / `::1` by default, or optionally on all local network interfaces `0.0.0.0` if enabled by the user).
- The server receives local Click'n'Load (`CNL`, `CNL2`, `DLC`, `FlashGot`) requests from your browser or local tools — including links, encrypted CNL2 payloads (decrypted locally on-device), DLC container data, package names, optional source/referer URLs, optional archive extraction passwords, and destination folder paths — and forwards them AES-128-CBC encrypted to your active JDownloader 2 instance.
- On Android, a foreground service (`ClickNLoadForegroundService`, type `specialUse`) with an ongoing local notification keeps this local server reachable while you switch to a web browser.

---

## 4. Local Storage, Security & Backups

All app data stored by MyJDownloader Mobile remains strictly inside the app's private Android storage directory (`LocalApplicationData/JDownloaderAvalonia`):

- **Encrypted session storage (`session.dat`):** Stores your normalized email address, app key, session/regain tokens, and derived cryptographic secrets/encryption tokens (never your plaintext password). On Android, this file is encrypted at rest using hardware-backed **AES-256-GCM** via **`AndroidKeyStore`**.
- **App preferences (`preferences.json`):** Stores non-sensitive settings such as theme, foreground/background polling intervals, direct-connection preference, clipboard banner toggle, notification preferences, and Click'n'Load settings.
- **Active device ID (`active_device.txt`):** Stores the identifier of your last selected JDownloader device.
- **Click'n'Load history (`cnl_history.json`):** Stores up to 200 recently received Click'n'Load packages locally (including links, DLC container payloads, package names, source/referer URLs, optional extraction passwords, destination folder, timestamps, and forwarding status) so you can review, re-send, or delete them.
- **Cloud backups disabled:** `android:allowBackup="false"` is set in `AndroidManifest.xml`, preventing Android Auto Backup from backing up app or session files to Google Drive.

---

## 5. Android Permissions

The app requests only the minimum permissions needed to function:

| Permission | Purpose | Optional? |
|---|---|---|
| `android.permission.INTERNET` | Connect to `api.jdownloader.org` and your JDownloader 2 instance (relay or LAN). | Required |
| `android.permission.ACCESS_NETWORK_STATE` | Check network availability for connections. | Required |
| `android.permission.POST_NOTIFICATIONS` | Display local event notifications and the ongoing Click'n'Load foreground service notification on Android 13+ (API 33+). | Optional (revocable anytime in Android Settings or in-app *Settings*) |
| `android.permission.FOREGROUND_SERVICE` | Keep the local Click'n'Load HTTP server active while you switch to another app (such as a browser). | Used only when Click'n'Load is enabled (stoppable anytime in-app or via notification) |
| `android.permission.FOREGROUND_SERVICE_SPECIAL_USE` | Declare the special-use foreground service type required by Android 14+ (API 34+) for the local Click'n'Load HTTP server. | Used only when Click'n'Load is enabled |

File selection uses Android's system file picker on explicit user action. The app does **not** request broad storage access, location, camera, microphone, contacts, phone state, or Advertising ID permissions.

---

## 6. Third-Party Services

1. **AppWork GmbH — MyJDownloader API (`https://api.jdownloader.org`):**  
   The sole external API contacted by the app to authenticate your MyJDownloader account, discover your devices, and relay encrypted RPC traffic when direct LAN access is unavailable. Processing by AppWork GmbH is governed by the [MyJDownloader Privacy Policy](https://my.jdownloader.org/legal/privacy.html).
2. **Google Play Store:**  
   Distribution, updates, and platform-level diagnostics provided by Google Play are governed by the [Google Privacy Policy](https://policies.google.com/privacy).
3. **External Websites:**  
   Opened in your default browser only when you explicitly tap a link (e.g., browser-based captcha challenges).

---

## 7. Data Retention & Deletion

Because the developer stores no personal data on external servers, you have full control over all locally stored data:

- **Sign Out:** Tapping **Sign Out** in *Settings* sends a best-effort `/my/disconnect` request to MyJDownloader and immediately deletes your locally stored encrypted session (`session.dat`) and active device ID (`active_device.txt`).
- **Click'n'Load History:** You can delete individual entries or clear the entire local Click'n'Load history (`cnl_history.json`) at any time in the *Click'n'Load* tab.
- **Clear App Data / Uninstall:** Clearing app storage in Android System Settings or uninstalling the app permanently removes all remaining local files (`preferences.json`, `cnl_history.json`) and invalidates the app's local `AndroidKeyStore` encryption key.
- **MyJDownloader Account:** To delete your MyJDownloader account itself, manage or delete your account directly with AppWork GmbH at [https://my.jdownloader.org](https://my.jdownloader.org).

---

## 8. Google Play Data Safety Summary

For transparency regarding the Google Play Store **Data safety** section:

- **Data collected by the developer:** None.
- **Data shared with third parties by the developer:** None.
- **Data transmission & encryption:**
  - Cloud relay communication with `https://api.jdownloader.org` uses enforced HTTPS (TLS).
  - All device commands and responses (including direct LAN connections) are additionally encrypted end-to-end with AES-128-CBC using your device encryption token.
- **Data deletion:** Users can delete local session data immediately via **Sign Out** in *Settings*, clear Click'n'Load history in the *Click'n'Load* tab, or remove all local app data via Android Settings / uninstalling the app.

---

## 9. Your Rights Under GDPR (EU & EEA Users)

If you are located in the European Union or European Economic Area, the General Data Protection Regulation (GDPR) grants you the following rights with respect to any personal data processed:

- **Legal bases:** Processing performed locally on your device and communication initiated by you with your MyJDownloader account is carried out to provide the requested app functionality (**Art. 6(1)(b) GDPR**) or, for optional features such as notifications, based on your consent (**Art. 6(1)(a) GDPR**).
- **Your rights:** Right of access (Art. 15), right to rectification (Art. 16), right to erasure (Art. 17), right to restriction of processing (Art. 18), right to data portability (Art. 20), right to object (Art. 21), right to withdraw consent at any time without affecting prior processing (Art. 7(3)), and the right to lodge a complaint with a competent data protection supervisory authority (Art. 77).

Since the developer does not collect or store your personal data on any server, local deletion can be performed directly by you as described in Section 7. For data processed by AppWork GmbH on `api.jdownloader.org`, please contact AppWork GmbH directly per their privacy policy.

---

## 10. Children's Privacy

This app is not directed to children under the age of 13 (or 16 in the EEA where applicable), and the developer does not knowingly collect personal data from children.

---

## 11. Changes to This Privacy Policy

This Privacy Policy may be updated from time to time to reflect app updates or legal requirements. Any changes will be published in this document with an updated **Last updated** date at the top.
