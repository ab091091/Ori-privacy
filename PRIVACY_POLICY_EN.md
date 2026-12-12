# Ori Privacy Policy

Effective date: December 12, 2026

## Contents

- [Data covered](#data-covered-by-this-policy)
- [Developer collection and sharing](#whether-the-developer-collects-or-shares-data)
- [Permissions and system features](#device-permissions-and-system-features)
- [Storage, retention, and deletion](#local-storage-retention-and-deletion)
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
- Does not operate an Ori cloud-sync, analytics, advertising, care-data, or pet-health-data backend.
- Ori does not send care records or photos to the developer. Storage and sharing services you choose may receive files, including scheduled backups you enable.
- Does not use advertising or cross-app tracking.
- Does not sell user data or provide it to third parties for advertising or data-broker purposes.

This means that although Ori processes user-created care data locally on the device, SenBNS does not collect that primary care data onto servers it controls.

If a future release adds accounts, cloud sync, analytics, crash reporting, advertising, or another feature that sends data to SenBNS or a third party, this policy and the relevant store disclosures will be updated before that release is published.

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

Users can delete individual records or pets in the app. Related data is handled according to the app's data relationships when a pet is deleted. Ori currently has no server-side account or server-side user dataset, so there is no separate remote account data that must be deleted by contacting Ori.

## System Backup and Device Transfer

Ori does not operate its own cloud synchronization service. Where supported by the platform, Ori disables or excludes private app data from operating-system-managed backup:

- Android disables system cloud backup and device transfer for Ori private app data.
- iOS excludes the primary/recovery SQLite data, automatic backups under Application Support, and Ori's private attachment directory from device/iCloud backup.

## Export, Backup, and Restore

You can export and restore files manually. On Android you can also enable scheduled encrypted backups.

- Portable JSON backups may contain pet and care data and can optionally be protected with a password chosen by the user.
- Full backups with photos include pet albums, profile photos, and record attachments. You can protect the backup with a password.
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
