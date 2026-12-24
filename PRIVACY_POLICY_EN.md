# Ori Privacy Policy

> Starting with Ori 2.9.5 (33), the personal Walk page treats the base map and location preview separately. Ori 2.9.4 (32) keeps the choices described on December 24, 2026. In 2.9.3 (31) and earlier versions with maps, you must explicitly open the map for each view.

Last revised on December 24, 2026

You can take screenshots after unlocking Ori. When app lock is off, your recent apps screen may show app content. With app lock enabled, Ori requests that Android hide this preview. Its appearance depends on your device. Screenshots and screen sharing can reveal personal information.

## Contents

- [Data covered](#data-covered-by-this-policy)
- [Developer collection and sharing](#whether-the-developer-collects-or-shares-data)
- [Permissions and system features](#device-permissions-and-system-features)
- [Storage, retention, and deletion](#local-storage-retention-and-deletion)
- [Delete your Ori account](#delete-your-ori-account)
- [System backup and device transfer](#system-backup-and-device-transfer)
- [Export, backup, and restore](#export-backup-and-restore)
- [Data security](#data-security)
- [Pet health trends and reports](#pet-health-trends-and-reports)
- [Third-party apps and services](#third-party-apps-and-services)
- [Children's privacy](#childrens-privacy)
- [Policy updates](#policy-updates)
- [Contact and public policy URL](#contact-and-public-policy-url)

Ori is an offline-first app for pet care, pet health, training, and reminder tracking. It is designed so that data created by the user primarily stays on the user's own device, with the user deciding when to back up, export, or share it.

In this policy, the **Ori developer** is **SenBNS**.

## Data Covered by This Policy

Ori lets users enter or create:

- Pet profile information.
- Pet and shared household expenses, including currency, payment date, category, linked veterinary visits, notes and receipt photos. The ledger stays on your device. Full backups include saved expenses and receipts. Expense CSV exports include the entries and notes in your selected scope.
- Daily care records such as feeding, water, stool, walks, and weight.
- Vaccines, deworming, medication, supplements, and dose history.
- Veterinary visits, pet-health records, training sessions, reminders, and reminder completion history.
- Photo attachments and notes that the user explicitly adds.
- Per-pet care templates, observation journals, handover instructions and optionally entered contact names and phone numbers.
- App settings and device-local states related to notifications or biometric protection.

This information is used for in-app record keeping, search/history, pet-health trends and data-based insights, local reminders, health reports, backup, restore, and export actions initiated by the user.

## Whether the Developer Collects or Shares Data

The current version of Ori:

- Does not require an Ori account or sign-in.
- The offline build does not use cloud sync. Member builds may offer the optional features described below.
- Signing in and linking do not send care records to Firebase. Storage and sharing services you choose may receive files, including scheduled backups.
- Does not use advertising or cross-app tracking.
- Does not sell user data or provide it to third parties for advertising or data-broker purposes.

Ori does not upload local care records to Firebase without sync or cloud backup confirmation.

### Optional Ori account

This feature is available in builds that show Home → Settings → My account (Me → My account in earlier versions). Guests can continue without signing in. When you choose Google sign-in, Google and Firebase Authentication process your email address, name, Google profile (which may include a photo URL), account identifiers, authentication credentials, IP address and client information for authentication, account management and abuse prevention. The device keeps your session and may refresh credentials automatically. Firebase stores your edited display name. Your selected avatar stays on this device. Signing in does not enable diagnostic reports or upload care records.

Linking records requires separate confirmation and stores your account identifier on this device. After signing out, you need the same account to reopen these records. Unlinking allows guests on this device to access them. Restoring a backup removes the link. Backups do not include sign-in credentials. Linking does not provide cloud backup. Unlink each device and keep an encrypted backup before deleting your account.

### Ori Plus and encrypted cloud backup

When you sign in, Ori connects to Google Play to check plans and purchases. The Play Billing library may send technical logs to Google, such as connection or request results and information about the device model and system version. Google uses this information to diagnose problems with billing. These logs are separate from optional crash and performance reports.

When you start a purchase or Ori verifies one, Firebase may generate an installation ID and process a messaging token, your IP address and the function name to handle the request. Ori does not use the token to send marketing notifications. You can keep using the offline diary as a guest without signing in.

In builds offering Ori Plus, signing in queries Google Play for plans and purchases. Google Play processes payment. Our Firebase backend uses account identifiers, hashed identifiers, purchase tokens, plan, status and expiry to verify purchases, renewals and restored subscriptions. We store token hashes and do not store card numbers. Existing pet profiles remain editable after expiry. New shared care entries require an active plan from the family owner. Invited members share benefits only within the designated family.

When you confirm upload, Ori encrypts the complete backup, including private photos, receipts and care data, on your device. Firebase Cloud Storage processes your account ID, file size, photo count, checksum and transfer information. Free accounts can upload up to 16 MiB with up to 10 photos across all pets. Receipts count only toward file size. Plus allows 128 MiB without a separate photo count limit. Only successful uploads replace the previous file. Older backups up to 256 MiB remain downloadable. On import, Ori optimizes local copies of daily, training and pet photos by default (target longest edge 2048 pixels). Medical and observation photos default to original quality. You can switch for each import. Receipts and previous attachments are unchanged. Your password stays on your device and is required to recover the data. You can restore directly from the cloud or download a file. Ori decrypts and previews the backup locally before you confirm replacement. Adding missing attachments requires separate confirmation. After expiry you can still download or delete your backup. Deleting your Ori account blocks access and schedules removal of the cloud backup and subscription links. Cloud backups are stored in Taiwan. After replacement or deletion, the previous encrypted file is retained for seven days and cannot be downloaded through Ori. For account deletion, this period starts when the backend deletes the file. Google manages its transaction records. Cancel renewal separately in [Google Play subscriptions](https://play.google.com/store/account/subscriptions).

### Manual and automatic sync in supported member builds

The production Cloud Firestore database for personal sync and Family is located in Taiwan (asia-east1).

Only a signed-in user with a linked library can select Preview sync. Preview checks Firebase for existing records. After you select Sync now, Ori uses Google Cloud Firestore to store and merge pet profiles, daily care and expenses without visit links under your account ID. These records include dates, amounts and free-text notes. Avoid sensitive personal information in notes. Files, photos, receipts, visits and location are excluded. Sync does not provide end-to-end encryption. Keep a separate full encrypted backup.

Sync is manual by default. After a successful manual sync, you can separately enable automatic sync on each device. Ori may then sync the same categories in the background about every six hours on Free or hourly on Plus, including over mobile data when the app is closed. Offline work waits for a connection. Turn automatic sync off on the account screen. Signing out, switching accounts, unlinking and restoring a backup also turn it off. In-flight batches may finish. The device keeps your preference and last successful sync time outside portable backups.

Some batches may finish before an interruption. After deleting a synced care entry or expense without a visit link, you can confirm removal of its cloud copy under Deletions and recovery in your account. Until account deletion, a marker retains the account, record type, record ID, revision and time. Other devices stop uploading that record and ask before moving it to local recovery. Entries with files remain on the device. Recovery copies can include notes and amounts and stay on the device. Restoring creates a new record eligible for sync. Unlinking or restoring a backup clears local recovery copies.

Removing a pet, unlinking or signing out does not automatically delete cloud copies. Linking again may bring remaining records back. Account deletion blocks new writes and removes synced records before deleting the sign-in account. Retry if interrupted or contact us. A marker with your account ID and deletion time remains to prevent writes from old sessions.

According to [Firebase privacy information](https://firebase.google.com/support/privacy), Firebase Authentication processes authentication data in the United States and keeps logged IP addresses for a few weeks. Other authentication information is kept until deletion is requested and removed from live and backup systems within 180 days thereafter.

### Family in supported member builds

Admins and caregivers can invite caregivers or viewers with a single-use family code. Copying places it on the system clipboard. The QR code and shared link contain the same code. Anyone who obtains it can sign in, preview and join. Share it only with people and apps you trust. Nicknames and portraits you assign to other members stay on this device, separate for each account and family. They remain after sign-out. You can reset them in member details. Deleting your account in the app clears your local labels. Home shows the latest family activity and progress on today’s tasks. The family screen updates shared entries, summaries and tasks. Leaving the relevant screen or moving the app to the background stops these updates.

To prevent account deletion while you belong to a family, the service keeps a membership count and the ID of the last family you joined or left. Other members cannot read this counter. Deleting your account through the family-enabled build removes it.

The Family feature requires sign-in and an internet connection. Cloud Firestore stores family and pet names, account IDs, roles, the ID affected by the last membership change, invitations, verification codes, timestamps, care categories and notes you post, and task dates, times, categories, creators and completers. Members see member IDs, roles, pets, tasks and shared entries with authors. Admins and caregivers can view the family code. Signed-in holders of a valid code can retrieve the family name and ID, issuer ID, offered role and issue time before joining. When creating a family or managing linked pets, you may select existing pets and separately opt in to automatic sharing. While signed in to that account, this device shares the pet name, category, recorded time and measurements for new daily care entries. Offline entries wait locally and retry when the app is in the foreground and online. Past entries, private notes, photos, medical records, expenses and location are excluded. You can stop sharing and clear queued entries in My account. Requests already sent may still complete.

Codes expire after 24 hours or a membership change. Invitation data may remain until use or revocation. The code path and closure time then remain to prevent reuse. Older direct invitations are removed when accepted, declined or canceled. Leaving or removal ends access. The last affected account ID remains until the next membership change or closure. Shared entries and tasks remain until deleted or the family closes. Deletion markers for newer entries remain until closure. After closure, the family ID and closure time prevent reuse. Copies made by others cannot be recalled. Before deleting your account, resolve incoming invitations and leave your families. Owners must transfer ownership or disband first.

### Optional crash and performance reports

The standard offline build has no Firebase diagnostics SDKs. If your version shows “Send crash and performance reports” under “Diagnostics and sharing”, the option is off by default. Offline care works either way. Only after you enable it does Ori initialize Google Firebase Crashlytics and Performance Monitoring at the next cold start. They send diagnostics over the internet so SenBNS can investigate crashes, unresponsive screens and delays. Sharing the local log is a separate action.

Reports may include exception messages, stack traces, startup and screen timings, app version, device and operating system details, installation IDs and session IDs. Google also processes IP addresses to determine the country of origin of performance events. Ori does not attach care forms, photos, receipts or local diagnostic exports to these reports or use them for advertising.

You can turn reporting off in the same place. Changes take full effect at the next cold start. Queued reports may still be sent. Turning off reporting does not recall data already sent. The choice stays on this installation and is excluded from backups. According to [Google’s Firebase privacy information](https://firebase.google.com/support/privacy), deletion from live and backup systems starts after 90 days for crash stack traces and related identifiers, 30 days for performance events associated with IP addresses and 60 days for installation-associated and de-identified performance data. Use the contact below for questions or deletion requests.

### Walks and friends in supported versions

In 2.9.5 (33) and later, if you are new or have not made a choice before upgrading, Ori first tells you that the map connects to Google and can be turned off at any time. The personal Walk page then loads Google Maps automatically. Loading the base map does not request location permission or start a location preview, recording or sharing. You can turn the map off on the Walk page. A saved choice to turn it off stays in effect.

In 2.9.4 (32), the first visit asks you to open the map with location preview or continue without location. Choosing the latter leaves the map off. The map loads automatically on return only if you enabled it. Upgrading preserves either saved choice.

From 2.9.4 (32), Ori remembers choices on this device separately for each profile and library. Location preview requires your explicit choice and Android location permission. A previous one-time map choice or system permission alone does not enable it. If you already opted in, preview can resume on return. Only while the personal Walk setup page is visible and interactive, Ori uses Google Play services or Android location providers to show a fresh approximate or precise location and its estimated accuracy. You can still view the base map if you deny or revoke location permission. Preview saves no route and shares no location with family or friends.

Even without location preview, loading the base map sends map requests to Google. The map area and connection information may reveal your vicinity. Google uses IP addresses and request information to understand usage, a pseudonymous Maps SDK identifier to count daily users, and crash and diagnostic information to improve stability and services. You can revoke location permission in Android settings. To stop base map requests, turn the map off separately.

Leaving the page, switching apps or locking the screen temporarily closes the map and stops preview. A normal exit preserves your choice. Turning off the personal map stops the map and preview immediately. Once saved, they stay off on future visits. If Ori cannot confirm that the change was saved, both stay off after restart. An unexpected exit during use may also require you to confirm turning them off. Retrying only saves the off setting. You must choose to turn them back on. This does not stop an active GPS walk or independent sharing. The timer alone does not track location. Friend and history maps still require separate choices.

When you start a GPS walk, Ori first tries fused location from Google Play services, even if online maps are off. If the service is unavailable, a request fails or the signal is weak, Ori can also use Android's built-in location providers. When the estimated error exceeds 35 metres, Ori may briefly preview the point on this phone only. The walk feature does not save it to the route, count it toward distance, upload it or share it.

Depending on your phone's [Location Accuracy setting](https://support.google.com/android/answer/15157297?hl=en), Google may collect wireless signal, sensor and location data to improve positioning. This device setting is separate from Ori's map and sharing controls. Starting a GPS walk does not turn on family or friend sharing. Continuous sharing that you authorize separately follows the settings described below.

When you start a GPS walk and allow precise location, a foreground service records the phone's position while using other apps or with the screen locked. Return to Walk to pause or end recording. You can also stop from the notification if it appears. Separate continuous sharing may still use location. A timer and manual entries remain available. Precise routes, times, accuracy and distance are recorded locally. You can remove the route while keeping the summary. Uninstalling or changing devices can lose routes. Ordinary backups and personal sync retain their existing exercise scope. For private walks the SDK receives coordinates on the device to draw the route and endpoints. Friend maps use an authorized area or precise point with estimated error. The viewport may reveal your vicinity. Google receives the map area, IP address, device and app metadata, SDK identifier and crash diagnostics, and may collect interactions such as panning and zooming. Ori does not submit pet or friend identities, diary contents or route files to the map service. On friend and history maps, Hide map or leaving the screen closes that view. Walk recording works offline. See [Google Maps terms](https://maps.google.com/help/terms_maps/), [Google privacy policy](https://policies.google.com/privacy) and [SDK disclosure](https://developers.google.com/maps/documentation/android-sdk/play-data-disclosure).

Linked walks share pets, walker, time, status and distance via Firebase with the family and can complete the selected departure-day tasks on save. Summaries stay in the household. Live position and the full precise route after finishing each require separate opt-in per walk. No friendship is required. Approximate live sharing sends a roughly 200 m cell calculated on the device. Precise points include coordinates, accuracy and fix time. Routes include segment breaks and may reveal your home. Only members authorized at departure who still have access can view locations. Membership or role changes invalidate old location grants. Points are visible for up to 45 seconds from capture. Pause and finish stop live access. Stop live sharing alone or cancel both during the walk. Withdraw an uploaded route in family history separately from deleting your local copy. Complete cloud routes are scheduled for deletion after 30 days and incomplete uploads after one day. Offline operations, display refreshes and cleanup retries can delay removal. Copies saved by recipients cannot be recalled.

Optional friend features use Firebase for account IDs, chosen names, expiring invitations, relationships, blocks and reports. Code holders can preview the name and account ID. Family access is separate. Location sharing is off by default. You choose accepted friends, precision and duration before confirming each upload session to Firebase. By default the phone converts positions to a grid cell before transmission and sends the cell, fix time and estimated radius including positioning error and grid offset, which can span kilometres. Precise sharing sends the latest coordinates, estimated error and fix time. Recipients can take screenshots that cannot be recalled. They do not receive your route. Timed sharing lasts 15, 30 or 60 minutes and stops on pause or end. Continuous sharing is optional and uses a foreground service and battery outside walks, after leaving the screen, when locked and after ending a walk. Stop from Friends or the notification. System interruptions do not restart tracking automatically. The cloud stores recipients, mode, identifiers, expiry and last fix time per direction. While authorized, friends can see update time. A point stays visible for up to 45 seconds from capture, including offline. Stopping first ends local transmission. Reconnect to verify any pending revocation. Revocation, blocking or expiry removes access to position and time. Reads may remove stale points. A separate cleanup runs every minute. Physical deletion can be delayed by scheduling or retries. Account deletion clears cloud friendships and grants.

**Friend reports**

Reporting someone blocks them and revokes location sharing in both directions. Each report contains only the account IDs of the reporter and the reported person and the time the server accepted the report. It contains no location or route. Reports expire 30 days after acceptance and are removed by scheduled cleanup. If either person deletes their account sooner, account cleanup removes reports both sent and received by that account. Both rules also apply to unresolved reports. Scheduling, backlogs or retries may delay actual deletion. Report expiry does not lift the block.

## Device Permissions and System Features

- **Exact reminders:** When you choose exact timing for an important reminder, Android may ask for exact-alarm authorization. If denied or revoked, Ori uses ordinary battery-conscious scheduling. Categories and Do Not Disturb remain controlled by system settings; Ori does not request DND bypass access. You can hide pet names and health details; this is the default when app locking is enabled. Completion, skip, and confirmed medication-dose records remain local. Snoozes and scheduling state are not restored from backups.
- **Notifications:** If the user grants permission, Ori can schedule feeding, medication, and other care reminders. Declining notification permission does not affect normal record-keeping features.
- **Boot completion events (Android):** Used to restore or reschedule locally configured reminders after a device restart or app replacement/update.
- **File selection and sharing.** You can select files, share content or grant access to an automatic backup folder through Android. Ori retains read and write access to that folder for scheduled backups, verification and removal of older backups.
- **Biometrics:** Users may optionally protect access to the app with device biometric authentication. Authentication is handled by the operating system; Ori does not read or store fingerprints, face data, or other raw biometric information.

## Local Storage, Retention, and Deletion

First-step started/skipped/backup-guide states and automatic-backup scheduling and verification times are device-local metadata excluded from portable backups. Ori keeps at most the latest 100 local diagnostic events containing time, app version/build, fixed operation/stage/error codes and retry outcomes. They exclude health content, identifiers, file paths, raw exceptions and stack traces and are never uploaded automatically. Users can preview diagnostic content before choosing to share it.

Care, training, medical visit, observation and handover forms attempt to save unsubmitted fields and photos locally after one second of idle input, on backgrounding, or when you choose to keep a draft on leaving. Failed saves are shown in the form. Reopening offers continuation or discard. Valid drafts remain until successful saving or explicit discard. Changed or deleted originals and data restoration block direct overwrite. Drafts and draft photos are excluded from health reports, portable in-app backups and OS/iCloud backups. Saved search filters are also device-local preferences.

Ori keeps the primary pet-care database and private photos in app storage, usually until you delete the data, clear app storage or uninstall Ori. Copies saved or shared elsewhere may remain after you uninstall the app.

Users can delete individual records or pets in the app. Related data is handled according to the app's data relationships when a pet is deleted.

### Delete your Ori account

[Request account deletion without the app](https://ab091091.github.io/Ori-privacy/account-deletion.html)

First resolve incoming invitations and leave each family. Owners must transfer ownership or disband the family first. Unlink each device and keep any encrypted backups you need. Deletion removes your personal synced data and individual record deletion markers. An account deletion marker remains to block writes from old sessions. The Family retention terms above apply to shared entries.

If you created an Ori account, open Home → Settings → My account (Me → My account in earlier versions), unlink your records, choose Delete Ori account and verify again with Google. This deletes your Ori sign-in account and profile. Your Google account, local care records and exported files remain. If you cannot use the app, email [oribignose@gmail.com](mailto:oribignose@gmail.com) to request Ori account deletion. Include your sign-in email for verification. Do not send passwords, verification codes or care records.

## System Backup and Device Transfer

Where supported by the platform, Ori disables or excludes private app data from operating-system-managed backup:

- Android disables system cloud backup and device transfer for Ori private app data.
- iOS excludes the primary/recovery SQLite data, automatic backups under Application Support, and Ori's private attachment directory from device/iCloud backup.

## Export, Backup, and Restore

You can export and restore files manually. On Android you can also enable scheduled encrypted backups.

- Portable JSON backups may contain pet and care data and can optionally be protected with a password chosen by the user.
- Full backups with photos include pet albums, profile photos, and record attachments. You can protect the backup with a password. Your choice of pet illustration stays on this device and is excluded from backups and sync.
- CSV and PDF exports may contain pet care or pet-health information.

Android automatic backups include photos. Ori writes encrypted full backups to the folder you choose. A cloud provider may transfer and store these files in the background. Ori reads files back for verification and applies your retention setting only to older backups it can identify and verify as its own. More files may remain if verification fails.

For scheduled backups, Ori stores an encrypted copy of the automatic backup password on this device. Android Keystore protects the encryption key. Successfully disabling automatic backups clears the saved copy. Ori also attempts to cancel the schedule and release folder access. Existing exported files remain. Keep your password separately. The developer cannot recover it.

For manual exports, Ori prepares temporary files in private app storage, writes the selected document and reads it back. Verification cannot confirm cloud synchronization. An interrupted or failed export may leave an empty or incomplete file. Keep a known good backup and manage unwanted copies at the destination.

Portable restore does not treat notification authorization, notification scheduling, or biometric-enabled state as trusted state that can simply be restored across devices. These device-local settings must be re-established according to the permissions and configuration of the destination device.

In older Flutter versions, the optional 30-day export reminder is off by default. These versions keep automatic backups in private app storage and exclude photos. Export a full backup before removing the older app. You can share weekly summaries and handover cards. Handover contacts are excluded by default. You can select them before previewing. Check that the recipient saved the shared file.

## Data Security

Ori relies on the operating system's app sandbox to protect local private data and offers optional device-biometric locking. For cross-device storage, users can choose password-protected backups. If a user exports an unencrypted file, its security after leaving Ori depends on the destination selected by the user.

No local software can guarantee absolute security. Users should protect their device unlock method, backup passwords, and exported files.

## Pet Health Trends and Reports

Ori's health features concern **pet/veterinary care records only** and do not process human health or human medical data. Pet-health trends, data-based insights, and PDF reports summarize information entered by the user. They are not veterinary diagnoses, treatment recommendations, or emergency medical decisions. If there are concerns about a pet's health, users should consult a qualified veterinarian.

## Third-Party Apps and Services

The file provider, cloud folder or sharing app you choose may process files under its own privacy policy. This also applies to scheduled backups you enable. To remove external copies, check the files, trash and synchronization settings in that service.

## Children's Privacy

Ori is not designed specifically for children and does not operate a SenBNS-controlled server account system for collecting children's personal information. SenBNS will still complete Google Play's Target audience declaration according to the actual intended audience.

## Policy Updates

If Ori's features, permissions, third-party SDKs, or data-handling practices change, this policy will be updated before the relevant release is published. The effective date at the top of this page identifies the current policy version.

## Contact and Public Policy URL

- Developer: SenBNS
- Contact email: oribignose@gmail.com
- Privacy policy URL: https://ab091091.github.io/Ori-privacy/
