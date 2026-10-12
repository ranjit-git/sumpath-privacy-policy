# Privacy Policy

**Effective Date:** October 12, 2026

This Privacy Policy describes how we ("the Developer", "we", "us", or "our") collect, use, and handle information in connection with your use of our mobile application **SumPath: Math Puzzle Game** (the "App").

We are committed to respecting your privacy and protecting your personal data. By downloading, installing, or playing the App, you agree to the collection and use of information in accordance with this Privacy Policy.

---

## 1. Summary & Core Privacy Principles

* **No Account Required:** You do not need to register, log in, or provide any personal details (such as your name, email, or phone number) to play SumPath.
* **No Sensitive Data Collected:** We do not collect, access, or store contacts, microphone audio, camera feeds, files, or precise GPS location.
* **Local Game Saves:** Your game progress, level stars, streak, hints, and gems are stored locally on your device via `SharedPreferences`. We do not host your personal save file on external servers.
* **Encrypted Data in Transit:** All telemetry and network communication with our third-party service providers (Google Firebase and Google AdMob) is encrypted using industry-standard TLS/HTTPS protocols.

---

## 2. Information We and Our Third-Party Partners Collect

While we do not collect personally identifiable information directly, the App integrates certified third-party SDKs that collect diagnostic, analytical, and advertising identifiers:

### A. Device & Technical Identifiers
* **Google Advertising ID (AD_ID):** Used by Google AdMob and Firebase for ad attribution, ad fraud prevention, and analytics measurement.
* **Hardware & OS Details:** Device model, screen resolution, operating system version, system language/locale, and mobile carrier/network state (`ACCESS_NETWORK_STATE`).

### B. Usage & Gameplay Analytics (Firebase Analytics)
To balance game difficulty, identify drop-off rates, and refine the player experience, we track non-personally identifiable game events, including:
* **Progression Events:** `level_start` and `level_complete` (with level ID numbers).
* **Virtual Economy Events:** `earn_virtual_currency` and `spend_virtual_currency` (tracking when gems or hints are earned or spent).
* **User Properties:** Anonymous flags such as `is_premium_user` (whether ads are disabled) and `highest_level_unlocked`.
* **Screen Transitions:** Automatic screen tracking (`screen_view`) to identify navigation patterns through the Home, Level Map, Gameplay, Shop, and Settings screens.

### C. Crash & Performance Diagnostics (Firebase Crashlytics)
If the App crashes or encounters an unexpected exception, technical diagnostics are automatically recorded to help us deploy bug fixes:
* Stack traces and crash timestamps.
* Device state at the time of the error (e.g., orientation, free storage, memory usage).

### D. In-App Purchases & Financial Information (Google Play Billing)
* SumPath offers optional in-app purchases (such as gem bundles and a "Remove Ads" upgrade).
* All transactions are processed solely by the **Google Play Store (Google Play Billing)**. 
* **We never receive, process, or store your credit card, bank details, or billing address.** Google provides us only with an anonymous purchase token to validate and unlock your digital items.

---

## 3. Third-Party Service Providers

Our third-party partners collect and process data in accordance with their respective privacy policies. You can review their privacy documentation below:

* **Google Mobile Ads (AdMob):** Serves banner, interstitial, and rewarded video ads.  
  [Google Privacy & Terms](https://policies.google.com/privacy) | [AdMob Privacy Details](https://support.google.com/admob/answer/6128543)
* **Google Analytics for Firebase:** Provides aggregated gameplay and user journey analytics.  
  [Firebase Privacy Policy](https://firebase.google.com/support/privacy)
* **Firebase Crashlytics:** Collects stability and crash diagnostic logs.  
  [Crashlytics Data Processing](https://firebase.google.com/terms/crashlytics)
* **Google Play Services / Google Play Billing:** Powers in-app store transactions and Android platform services.  
  [Google Play Terms of Service](https://play.google.com/about/play-terms/)

---

## 4. Advertising & Monetization

SumPath is supported by advertisements to keep the game accessible to everyone:
* **Ad Formats:** The App displays Banner ads, Interstitial ads between levels, and user-initiated Rewarded Video ads (which grant optional in-game gems/hints upon completion).
* **Ad Removal Option:** Users can permanently disable all banner and interstitial advertisements at any time by purchasing the "Remove Ads" upgrade in the in-game Shop.
* **Personalized vs. Non-Personalized Ads:** Depending on your geographical location and consent choices, ads may be personalized based on your interests or non-personalized (contextual).

---

## 5. GDPR, UK Data Protection, and European User Consent

We strictly comply with the General Data Protection Regulation (GDPR) and UK Data Protection laws:
* **Consent Gathering (Google UMP SDK):** When users in the European Economic Area (EEA), the UK, or Switzerland open the App, Google's certified User Messaging Platform (UMP) presents a consent dialog before any ad tracking occurs.
* **User Choice:** Users can choose to consent to, reject, or customize advertising partners and cookies.
* **Revoking or Modifying Consent at Any Time:** You maintain the legal right to change your consent decision at any time. Inside SumPath, navigate to **Settings** and tap the **Privacy Options** button to re-open the official Google consent management form.

---

## 6. US State Privacy Rights (CCPA / CPRA)

For residents of California and other US states with applicable privacy legislation:
* We do not sell your personal information for monetary compensation.
* To the extent that sharing advertising identifiers (such as Android AD_ID) with third-party advertising networks may be defined as "sharing" or "targeted advertising," you can exercise your right to opt out through your Android device settings (**Settings > Google > Ads > Delete advertising ID** or **Opt out of Ads Personalization**).

---

## 7. Children’s Privacy (COPPA & Google Play Families Policy)

SumPath is an educational math and puzzle game suitable for general audiences of all ages, including families and children:
* **No Personal Data Collection from Children:** We do not knowingly collect, store, or solicit personally identifiable information from children under the age of 13 (or under 16 in applicable jurisdictions).
* **Appropriate Advertising:** In accordance with Google Play's Families Policy and the Children’s Online Privacy Protection Act (COPPA), any advertising delivered to child audiences is strictly non-personalized and filtered through Google AdMob's family-safe content ratings.
* If you are a parent or legal guardian and believe that your child has provided us with personal information, please contact us immediately at **pahan.ranjit.0201@gmail.com**, and we will promptly delete any such data.

---

## 8. Data Retention and Deletion

* **Local Game Data:** You have complete control over your local save data. You can delete all game progress, scores, hints, and local settings at any time by clearing the App's storage in your device settings (`Settings > Apps > SumPath > Storage > Clear Data`) or by uninstalling the App.
* **Aggregated Diagnostics:** Analytics and crash telemetry retained by Firebase are pseudonymized, aggregated, and automatically purged according to Firebase’s standard retention schedules (typically 14 months for analytics).

---

## 9. Security

We take the security of your data seriously. While no mobile transmission or electronic storage method can guarantee 100% security, the App and its third-party SDK partners employ industry-standard encryption (HTTPS/TLS) and administrative safeguards to prevent unauthorized access, alteration, or disclosure.

---

## 10. External Links

The App may contain links to third-party websites or services (for example, clicking on an advertisement, opening our hosted Privacy Policy link, or viewing our store page via the in-app review dialog). We do not operate or control these third-party websites and are not responsible for their content or privacy practices. We strongly recommend reviewing the privacy policies of any external websites you visit.

---

## 11. Changes to This Privacy Policy

We may update our Privacy Policy periodically to reflect changes in our legal obligations, features, or third-party service policies. We will notify users of any updates by revising the **Effective Date** at the top of this policy and publishing the revised version at:
[https://ranjit-git.github.io/sumpath-privacy-policy/](https://ranjit-git.github.io/sumpath-privacy-policy/)

Your continued use of the App following the posting of an updated Privacy Policy constitutes acceptance of those changes.

---

## 12. Contact Us

If you have any questions, feedback, or concerns regarding this Privacy Policy or our data practices, please contact us at:

* **Developer Email:** [pahan.ranjit.0201@gmail.com](mailto:pahan.ranjit.0201@gmail.com)
* **Application:** SumPath: Math Puzzle Game
