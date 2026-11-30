# Privacy Policy

**Effective Date:** November 29, 2026

This Privacy Policy describes how we ("the Developer", "we", "us", or "our") collect, use, and handle information in connection with your use of our mobile application **SumPath: Math Puzzle Game** (the "App") across Android and iOS devices.

We are committed to respecting your privacy and protecting your personal data. By downloading, installing, or playing the App, you agree to the collection and use of information in accordance with this Privacy Policy.

---

## 1. Summary & Core Privacy Principles

* **No Account Required:** You do not need to register, log in, or provide any personal details (such as your name, email, or phone number) to play SumPath.
* **No Sensitive Data Collected:** We do not collect, access, or store personal contacts, microphone audio, camera feeds, photos, files, or precise GPS location.
* **Local Game Saves:** Your game progress, level stars, streak, hints, and gems are stored locally on your device via `SharedPreferences` (Android) and `NSUserDefaults` (iOS). We do not host your personal save file on external servers.
* **Local-Only Notifications:** Reminder notifications (daily puzzles and streak alerts) are generated entirely on-device by system timers. We do not operate remote push servers or store device push tokens.
* **Encrypted Data in Transit:** All telemetry and network communication with our third-party service providers (Google Firebase and Google AdMob) is encrypted using industry-standard TLS/HTTPS protocols.

---

## 2. Information We and Our Third-Party Partners Collect

While we do not collect personally identifiable information directly, the App integrates certified third-party SDKs that collect diagnostic, analytical, configuration, and advertising identifiers:

### A. Device & Technical Identifiers
* **Advertising & Attribution Identifiers:** Google Advertising ID (`AD_ID` on Android) used by Google AdMob and Firebase for ad attribution, ad fraud prevention, and analytics measurement. On iOS, SumPath does not request App Tracking Transparency (ATT) tracking (`NSPrivacyTracking` is `false` in `PrivacyInfo.xcprivacy`) and relies on Apple's privacy-preserving `SKAdNetwork` for ad attribution rather than collecting IDFA.
* **Hardware & OS Details:** Device model, screen resolution, operating system version, system language/locale, and network connectivity state.

### B. Usage & Gameplay Analytics (Firebase Analytics)
To balance puzzle difficulty, identify drop-off rates, evaluate feature variants, and refine the player experience, we track non-personally identifiable game events, including:
* **Progression Events:** `level_start`, `level_complete` (with level ID numbers), and `daily_challenge_completed` (with streak counts).
* **Virtual Economy Events:** `earn_virtual_currency` and `spend_virtual_currency` (tracking when gems or hints are earned or spent).
* **A/B Testing & Interaction Events:** `sumpath_cta_impression`, `sumpath_cta_click`, `sumpath_cta_reward_earned`, and `notification_opened`.
* **User Properties:** Anonymous aggregated attributes such as `is_premium_user` (whether non-rewarded ads are disabled) and `highest_level_unlocked`.
* **Screen Transitions:** Automatic screen tracking (`screen_view`) to identify navigation patterns through the Home, Level Map, Gameplay, Shop, and Settings screens.

### C. Crash & Performance Diagnostics (Firebase Crashlytics)
If the App crashes or encounters an unexpected exception, technical diagnostics are automatically recorded to help us deploy bug fixes:
* Stack traces, error logs, and crash timestamps.
* Device state at the time of the error (e.g., orientation, free storage space, memory usage).

### D. Dynamic Configuration & Feature Flags (Firebase Remote Config)
The App uses Firebase Remote Config to fetch dynamic gameplay parameters (such as ad display intervals, UI button variations, and update check thresholds). These requests transmit standard client parameters (app version, OS version, locale, and approximate country code) to return appropriate game settings without collecting personal information.

### E. In-App Purchases & Financial Information (Google Play & Apple App Store)
* SumPath offers optional in-app purchases (including gem bundles, a "Starter Pack", and a "Remove Ads" upgrade).
* All transactions are processed solely by the **Google Play Store (Google Play Billing)** on Android and the **Apple App Store (StoreKit)** on iOS.
* **We never receive, process, or store your credit card, bank details, or billing address.** The platform store provides us only with an anonymous cryptographic purchase token/receipt to validate and deliver your digital items.

---

## 3. Third-Party Service Providers

Our third-party partners collect and process data in accordance with their respective privacy policies. You can review their privacy documentation below:

* **Google Mobile Ads (AdMob):** Serves banner, interstitial, and rewarded video ads.  
  [Google Privacy & Terms](https://policies.google.com/privacy) | [AdMob Privacy Details](https://support.google.com/admob/answer/6128543)
* **Google Analytics for Firebase:** Provides aggregated gameplay and user journey analytics.  
  [Firebase Privacy Policy](https://firebase.google.com/support/privacy)
* **Firebase Crashlytics:** Collects stability and crash diagnostic logs.  
  [Crashlytics Data Processing](https://firebase.google.com/terms/crashlytics)
* **Firebase Remote Config:** Delivers dynamic configuration, feature flags, and update settings.  
  [Firebase Remote Config Terms](https://firebase.google.com/terms/remote-config)
* **Google Play Services & Google Play Billing:** Powers in-app store transactions and Android platform services.  
  [Google Play Terms of Service](https://play.google.com/about/play-terms/)
* **Apple App Store & StoreKit:** Powers in-app purchases and iOS platform services.  
  [Apple Privacy Policy](https://www.apple.com/legal/privacy/)

---

## 4. Advertising & Monetization

SumPath is supported by advertisements to keep the game accessible to everyone:
* **Ad Formats:** The App displays Banner ads, Interstitial ads between levels, and user-initiated Rewarded Video ads (which grant optional in-game gems/hints upon completion).
* **Permanent Ad Removal:** Players can permanently disable all banner and interstitial advertisements at any time by purchasing either the **"Remove Ads"** upgrade or the **"Starter Pack"** in the in-game Shop.
* **Personalized vs. Non-Personalized Ads:** Depending on your geographical location and consent choices, ads may be personalized based on your interests or non-personalized (contextual).

---

## 5. Local Notifications & Device Alarms

* **On-Device Scheduling:** SumPath features optional reminder notifications to notify you when the Daily Math Puzzle is ready (9:00 AM) or when your active streak needs protection (8:00 PM).
* **No Remote Tracking:** All notifications are scheduled locally on your device hardware using standard operating system alarm and timer APIs (`flutter_local_notifications`). We do not use remote notification servers, nor do we collect or transmit device push tokens.
* **User Control:** On Android 13+ (API 33+) and iOS, notifications require your explicit runtime permission. You can enable or disable notifications at any time inside the App (**Settings > Notifications**) or via your operating system's application settings.

---

## 6. GDPR, UK Data Protection, and European User Consent

We strictly comply with the General Data Protection Regulation (GDPR) and UK Data Protection laws:
* **Consent Gathering (Google UMP SDK):** When users in the European Economic Area (EEA), the UK, or Switzerland open the App, Google's certified User Messaging Platform (UMP) presents a consent dialog before any ad tracking occurs.
* **User Choice:** Users can choose to consent to, reject, or customize advertising partners and cookies.
* **Revoking or Modifying Consent at Any Time:** You maintain the legal right to change your consent decision at any time. Inside SumPath, navigate to **Settings** and tap the **Privacy Options** button to re-open the official Google consent management form.

---

## 7. US State Privacy Rights (CCPA / CPRA)

For residents of California and other US states with applicable privacy legislation:
* We do not sell your personal information for monetary compensation.
* To the extent that sharing advertising identifiers with third-party advertising networks may be defined as "sharing" or "targeted advertising," you can exercise your opt-out rights:
  * **On Android:** Go to **Settings > Google > Ads > Delete advertising ID** or **Opt out of Ads Personalization**.
  * **On iOS:** SumPath does not enable cross-app IDFA tracking (`NSPrivacyTracking` is `false`). You can also manage Apple ad personalization under **Settings > Privacy & Security > Apple Advertising**.

---

## 8. Children’s Privacy (COPPA & Age Requirements)

SumPath is a general-audience math and logic puzzle game and is **not directed to children under the age of 13** (or the applicable age of digital consent in your jurisdiction, such as 13–16 in the EEA/UK):
* **No Personal Data Collection from Children:** We do not knowingly collect, store, or solicit personally identifiable information from children under 13 (or the applicable minimum age in your region).
* **Parental Notice:** If you are a parent or legal guardian and believe that your child has provided us with personal information, please contact us immediately at **pahan.ranjit.0201@gmail.com**, and we will promptly delete any such data.

---

## 9. Apple App Store Privacy Manifest Compliance

In accordance with Apple's App Store privacy manifest requirements (effective Spring 2024), SumPath declares the following API categories in its bundled `PrivacyInfo.xcprivacy`:
* **User Defaults (`NSPrivacyAccessedAPICategoryUserDefaults`):** Reason `CA92.1` — to read and write player game progress, settings, and locally earned currency.
* **System Boot Time (`NSPrivacyAccessedAPICategorySystemBootTime`):** Reason `35F9.1` — to measure elapsed time for in-game timers, animations, and audio effects.
* **Disk Space (`NSPrivacyAccessedAPICategoryDiskSpace`):** Reason `E174.1` — to ensure sufficient storage is available before saving local cache or game levels.
* **File Timestamp (`NSPrivacyAccessedAPICategoryFileTimestamp`):** Reason `C617.1` — to verify integrity and modification times of local game assets and save files.

---

## 10. Data Retention and Deletion

* **Local Game Data:** You have complete control over your local save data. You can delete all game progress, scores, hints, and local settings at any time:
  * **On Android:** Clear the App's storage via **Settings > Apps > SumPath > Storage > Clear Data**, or uninstall the App.
  * **On iOS:** Delete or uninstall the App from your home screen or App Library, which completely deletes the App's sandbox container and all local data.
* **Aggregated Diagnostics:** Analytics and crash telemetry retained by Firebase are pseudonymized, aggregated, and automatically purged according to Firebase’s standard retention schedules (typically 14 months for analytics).

---

## 11. Security

We take the security of your data seriously. While no mobile transmission or electronic storage method can guarantee 100% security, the App and its third-party SDK partners employ industry-standard encryption (HTTPS/TLS) and administrative safeguards to prevent unauthorized access, alteration, or disclosure.

---

## 12. External Links

The App may contain links to third-party websites or services (for example, clicking on an advertisement, opening our hosted Privacy Policy link, or viewing our store page via the in-app review dialog). We do not operate or control these third-party websites and are not responsible for their content or privacy practices. We strongly recommend reviewing the privacy policies of any external websites you visit.

---

## 13. Changes to This Privacy Policy

We may update our Privacy Policy periodically to reflect changes in our legal obligations, features, or third-party service policies. We will notify users of any updates by revising the **Effective Date** at the top of this policy and publishing the revised version at:
[https://ranjit-git.github.io/sumpath-privacy-policy/](https://ranjit-git.github.io/sumpath-privacy-policy/)

Your continued use of the App following the posting of an updated Privacy Policy constitutes acceptance of those changes.

---

## 14. Contact Us

If you have any questions, feedback, or concerns regarding this Privacy Policy or our data practices, please contact us at:

* **Developer Email:** [pahan.ranjit.0201@gmail.com](mailto:pahan.ranjit.0201@gmail.com)
* **Application:** SumPath: Math Puzzle Game
