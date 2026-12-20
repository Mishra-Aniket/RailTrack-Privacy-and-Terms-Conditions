# Privacy Policy for RailTrack

**Effective Date:** December 20, 2026
**Last Updated:** December 20, 2026
**App Version:** `1.0.0`
**Application Identifier:** `com.railtrack.app.railtrack`
**Developer / Publisher:** Aniket Mishra

---

> **Independent App Notice:** RailTrack is an **independent, privately developed transit utility** and is **NOT** affiliated with, endorsed by, sponsored by, or operated by **Indian Railways, CRIS, IRCTC, or any government agency**. RailTrack does **not** issue tickets, process railway payments, or access confidential government databases.

---

## 1. Our Privacy Commitment
RailTrack is engineered with a **local-first, privacy-by-design** approach aligned with India's **Digital Personal Data Protection Act, 2023 (DPDP Act)** and **Google Play / Apple App Store** data safety principles.

- **No account required:** You can search trains, view timetables, check routes, and use coach tools without creating an account or signing in.
- **No ad networks or data brokers:** We do **not** embed third-party advertising SDKs, sell personal information, or track you across unrelated apps or websites.
- **Minimal, opt-in permissions:** Location, microphone, and notifications are requested only when you choose to use a feature that needs them.

---

## 2. Information Processed & How It Is Used

### A. Device Storage (Stays On Your Device)
To work reliably in low-connectivity or offline corridors, RailTrack stores the following locally on your device:
- Selected language preference (13 Indian languages), theme (`System` / `Light` / `Dark`), and display settings.
- Recent/pinned trains, chosen boarding/destination stations, coach/seat reminders, and checklists.
- Offline corridor packs (timetables, nearby places summaries, and cached map tiles with automatic expiry).
- Optional **encrypted PNR & ticket entries**: Stored **only on your device** in OS-protected secure storage (Android Keystore / iOS Keychain) **only when you explicitly enable it**. PNR numbers are masked in lists by default.

### B. User-Initiated PNR & Live Status Lookups
- When you tap **Check status** for a 10-digit PNR, the PNR is transmitted over encrypted HTTPS solely to retrieve the requested status response.
- RailTrack does **not** permanently log your PNR on public endpoints, analytics systems, or family-sharing links.
- Public train-number and station-code queries transmit only non-personal transit identifiers (e.g., train number, station code, origin run date).

### C. Location Data (Optional & Opt-In)
- **Foreground / In-App GPS:** Used only when you enable the **GPS Speedometer**, **Nearby Stations**, **Inside-Train GPS**, or tap to include live GPS coordinates in a **Smart 139 / RailMadad draft**.
- **Offline Geofence Wake-Up Alarm:** Used locally on your device to alert you before reaching your chosen station.
- **We do not upload, sell, or continuously track your background location on remote servers.**

### D. Microphone & Speech Input (Optional & Opt-In)
- Used **only** when you tap the voice search icon to dictate a station or train name in English/Hindi. Audio is processed by your operating system's speech-recognition service and is **not** recorded or stored by RailTrack.

### E. Notifications, Live Updates & Widgets
- Used to deliver optional **station wake-up alarms**, **platform-change alerts**, **boarding reminders**, and **lock-screen / Dynamic Island / Android Live Update** journey cards.
- Note: When lock-screen live updates are enabled, train route/next-stop details may be visible on a locked screen. You can disable this anytime under **Settings → Live Updates & Device**.

### F. Diagnostics
- Optional on-device diagnostic logs record non-personal technical errors locally to help troubleshoot app issues. They do **not** include PNRs, names, phone numbers, or passwords.

---

## 3. Third-Party Services & Links
RailTrack may communicate over HTTPS with standard third-party infrastructure strictly to fulfill user requests:
- **Map Tile & Geographic Services:** To render interactive maps and nearby station/landmark details (plain attribution is displayed as required by open-data licenses).
- **Public Transit & Enquiry Gateways:** To fetch schedules, running status, and user-requested PNR status.
- **External Links:** Tapping links to **Google Maps**, **Indian Railways / IRCTC**, or **RailMadad (`139`)** opens external websites or apps governed by their own independent privacy policies.

---

## 4. Emergency & Safety Messages (112 / 139 / RailMadad)
- The **Smart 139 / RailMadad** message composer generates a **local text draft** on your device to help you paste accurate journey context faster.
- **RailTrack does NOT automatically send SMS messages, place calls, or dispatch emergency responders.** For immediate danger, always dial **112** directly.

---

## 5. Data Sharing & Security
- We **never sell, rent, or trade** your personal data.
- All network communications use **TLS/HTTPS encryption**.
- Sensitive local data (such as opted-in PNR entries) is protected using platform secure storage (**Android Keystore / iOS Keychain**).
- Family pickup cards and SMS summaries are shared **only when you explicitly tap Share or Copy**.

---

## 6. Your Rights & Data Deletion (DPDP Act 2023)
Because RailTrack stores personal journey data locally on your device, you remain in full control:
- **Access & Export:** View saved trips, pinned trains, and diagnostics directly inside the app.
- **Erase Specific Items:** Remove any active trip (**End trip**), saved PNR, offline pack, or alarm inside the app at any time.
- **Erase All App Data:** Uninstall RailTrack or clear app storage in your phone's system settings (**Settings → Apps → RailTrack → Storage → Clear Data**). This permanently deletes all local data, preferences, cached maps, and encrypted ticket entries.
- Full instructions are available on our [Data Deletion page](./delete-data.html).

---

## 7. Children's Privacy
RailTrack is a general-audience transit utility and does not knowingly collect personal information from children under 13 years of age (or under 18 where applicable under Indian law without parental consent).

---

## 8. Changes to This Privacy Policy
We may update this Privacy Policy from time to time to reflect app improvements or legal requirements. Material updates will be reflected by updating the **Effective Date** and **Last Updated** fields above and inside the app's **Privacy & Policies** screen.

---

## 9. Contact Us
If you have questions, grievances, or privacy requests regarding RailTrack:
- **Developer / Grievance Contact:** Aniket Mishra
- **Support Channel:** Open a request via [GitHub Issues](https://github.com/Mishra-Aniket/RailTrack-Privacy-and-Terms-Conditions/issues) or use the developer contact email displayed on the official Google Play Store listing.
