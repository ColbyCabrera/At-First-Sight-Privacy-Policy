# Privacy Policy for At First Sight

**Effective Date:** December 25, 2026  
**Publisher:** LunaWorks (Colby Cabrera)  

Welcome to **At First Sight**, a sight-reading trainer mobile application. This Privacy Policy describes how we handle information in connection with your use of the At First Sight application on Android and iOS.

We are committed to protecting your privacy, providing an offline-first experience, and ensuring full transparency regarding data handling.

---

## 1. Privacy Philosophy & No Account Requirement

At First Sight is built with an offline-first design:
- **No User Accounts:** You are not required to create an account, log in, or register to use the application.
- **No Personal Identifiers:** We do not collect, request, or store personal identifiers such as your name, physical address, phone number, contact list, or advertising identifiers (`AD_ID`) on any external server.

---

## 2. Local Application Data (On-Device Storage)

To provide settings persistence and progress tracking, At First Sight saves specific application data locally on your device. This data is stored using native platform storage mechanisms:
- **Android:** `SharedPreferences` and Jetpack DataStore files in the app's private storage
- **iOS:** `NSUserDefaults` and DataStore files in the app's private storage
- **JVM/Desktop:** `java.util.prefs.Preferences`

The specific data stored locally includes:

### 2.1. Daily Generation Limit Data
Used to track and enforce daily sheet music generation limits for free-tier users.
- **Last Sheet Generation Date:** Timestamp string of the last generated sheet.
- **Sheets Generated Today:** Integer counter of sheets generated on the current day.

### 2.2. Practice Statistics
Used to record and display your sight-reading training progress and achievements.
- **Last Active Date:** Date string representing your last active practice session.
- **Streak Count:** Integer representing consecutive practice days.
- **Total Sheets:** Cumulative count of practice sheets generated.
- **Sum of Difficulties:** Integer used to compute average difficulty levels.
- **Recent Activities Log:** Serialized JSON list of recent practice records (sheet parameters and completion status).

### 2.3. Presets & Learning Progress
Used to restore your practice setup and learning progress between sessions.
- **Saved Presets & Trainer Settings:** Your saved practice setups and most recent trainer options.
- **Lesson Progress:** The lessons you have started or completed.
- **Practice History & Recent Exercises:** Records of past practice and recently generated exercises.

### 2.4. App & Analytics Preferences
- **Theme Mode:** Chosen visual theme (System Default, Light Mode, or Dark Mode).
- **Analytics Collection Toggle:** Boolean flag recording your preference for enabling or disabling telemetry.
- **Practice Reminder Settings:** Whether reminders are enabled, and the time you chose.

> **No Developer Servers:** We do not send the local data listed above to our own servers, and we cannot access it. Your device's own backup feature may copy some of it, as described in Section 2.5. Optional usage analytics are described separately in Section 4.2.

### 2.5. Device Backup & Transfer
At First Sight supports the standard backup and device-transfer features built into Android and iOS. These are provided by your operating system and controlled by your device settings, not by us.
- **Android:** If backup is turned on, Android may save your presets, trainer settings, theme, practice statistics, practice history, lesson progress, and recent exercises to your Google account, and may copy them to a new phone during setup. Daily limit counters, reminder settings, and your analytics preference are not included. See [Google's Android backup help](https://support.google.com/android/answer/2819582).
- **iOS:** If iCloud Backup or a computer backup is turned on, your device backup may include the app's local data.

Backups are stored by Google or Apple under your account and are subject to their privacy policies. We do not receive them and cannot access them. You can turn backup off in your device settings.

---

## 3. Permissions Requested & Purpose

At First Sight requests specific Android device permissions to operate:

### 3.1. Internet Access (`android.permission.INTERNET`)
Required for external network communication:
- **Subscription Verification:** Communicates with RevenueCat's secure servers (`api.revenuecat.com`) to check subscription status and verify entitlements.
- **Usage Telemetry:** Sends optional anonymized analytics events to Firebase Analytics (if enabled).
- **Offer Notifications (Android):** Connects to Firebase Cloud Messaging to receive occasional offers (see Section 4.3).

### 3.2. Network State & Wake Lock (`android.permission.ACCESS_NETWORK_STATE`, `android.permission.WAKE_LOCK`)
- **Network Check:** Verifies network availability before attempting network requests such as subscription checks.
- **Background Dispatch:** Ensures system wake lock for brief background dispatching of analytics batches.

### 3.3. Vibration Controls (`android.permission.VIBRATE`)
- **Haptic Feedback:** Interacts with the device's haptic feedback engine (via `pulsar-kmp`) to provide subtle tactile responses when selecting difficulty levels, adjusting key signatures, or pressing UI controls.

### 3.4. Notifications (`android.permission.POST_NOTIFICATIONS`, `android.permission.RECEIVE_BOOT_COMPLETED`)
- **Practice Reminders:** Optional reminders scheduled locally on your device. On Android, `RECEIVE_BOOT_COMPLETED` restores them after a restart.
- **Offers (Android):** Used to display occasional offers for At First Sight Pro. You can turn notifications off at any time in your device settings.

---

## 4. Third-Party Services & Analytics

### 4.1. RevenueCat SDK (Subscriptions & In-App Purchases)
We integrate the RevenueCat SDK to manage in-app subscriptions for **At First Sight Pro**.
- **Data Transmitted:** Anonymized purchase tokens and transaction receipts.
- **Payment Processing:** All financial transactions, billing details, and credit card processing are handled securely by Google Play Store (Android) or Apple App Store (iOS). We never collect or store payment card details.

### 4.2. Firebase Analytics (Optional Telemetry)
On Android and iOS, we use Google Firebase Analytics to collect anonymized telemetry (e.g., screens viewed, practice sessions completed, feature usage).
- **No Advertising Tracking:** Advertising ID collection (`com.google.android.gms.permission.AD_ID`) is explicitly disabled in our manifest and build configuration.
- **Opt-Out Control:** Analytics collection is optional. You can turn telemetry on or off at any time in **App Settings**.

### 4.3. Firebase Cloud Messaging (Android Offer Notifications)
On Android devices with Google Play services, we use Firebase Cloud Messaging to deliver occasional offers to free-tier users.
- **Data Transmitted:** Firebase assigns the app installation an identifier so that messages can be delivered. Free-tier installations are subscribed to a general offers topic, and Pro installations are unsubscribed from it.

### 4.4. Meta Ads Attribution (iOS)
On iOS, we use the Meta (Facebook) SDK and Meta Conversions API (via RevenueCat) to measure the effectiveness of our own App Store advertising campaigns using aggregated, privacy-preserving signals (Apple's SKAdNetwork and Meta's Aggregated Event Measurement).
- **Data Transmitted:** App install/activation events, anonymized app user identifiers, and subscription or purchase events (such as trial starts, subscriptions, and lifetime purchases) forwarded via RevenueCat.
- **No Cross-App Tracking:** We do not request Apple's App Tracking Transparency (ATT) permission or collect the iOS advertising identifier (`IDFA`), and advertiser tracking is disabled in the Meta SDK (`isAdvertiserTrackingEnabled = false`).

---

## 5. Children's Privacy

Because At First Sight does not collect or transmit personal identifiers or personal information, the application does not knowingly collect data from children under the age of 13. It is safe for musicians of all ages.

---

## 6. Data Retention & Deletion

Application data is stored on your device and, if you have device backup turned on, may also be held in your personal Google or Apple backup (see Section 2.5). We do not host or have access to this data.

You can delete the copy on your device at any time by uninstalling the application or clearing its data in your device settings. A backup copy may remain after that, and may be restored if you reinstall the app. You can manage or delete backups in your Google or Apple account settings.

---

## 7. Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Any updates will be posted to our official documentation. Continued use of the application after an update constitutes acceptance of the modified policy.

---

## 8. Contact Information

If you have questions or feedback regarding this Privacy Policy, please contact us:

- **Publisher/Developer:** LunaWorks (Colby Cabrera)
- **Support Email:** [colbycabrera.wd@gmail.com](mailto:colbycabrera.wd@gmail.com)
- **Support & FAQ:** [https://colbycabrera.github.io/sight-reading-trainer-support/](https://colbycabrera.github.io/sight-reading-trainer-support/)
- **Privacy Policy Repository:** [https://github.com/ColbyCabrera/At-First-Sight-Privacy-Policy](https://github.com/ColbyCabrera/At-First-Sight-Privacy-Policy)
