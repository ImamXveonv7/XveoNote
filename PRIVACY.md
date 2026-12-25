# Privacy Policy for XveoNote

**Effective Date:** December 25, 2026  
**Developer:** Imam Xveon  
**Contact:** xveons@gmail.com

XveoNote (`com.xveonote`) is a minimalist Android note-taking application designed with privacy in mind.

## 1. Local Data Storage
By default, XveoNote operates 100% offline. All notes, drafts, color tags, lock states, and app preferences are stored locally on your device. XveoNote does not include advertising SDKs, analytics, or third-party tracking libraries.

## 2. Optional Google Drive Backup & Sync
If you choose to connect your Google account, XveoNote requests only the following Google OAuth 2.0 scope:
- `https://www.googleapis.com/auth/drive.appdata`

This scope allows XveoNote to create, read, and update a single sync file (`xveonote_sync_v1.json`) inside your private Google Drive **App Data folder** (`appDataFolder`). XveoNote **cannot** view, read, modify, or delete any other files in your Google Drive.

All communication occurs directly over HTTPS between your device and Google's APIs. The developer does not operate any backend server and never receives, views, collects, stores, sells, or shares your notes or Google account credentials.

## 3. Token Security
OAuth access and refresh tokens are stored privately on your device inside the app's sandbox (encrypted via Android Keystore AES-GCM on Android 6.0 and above) and are excluded from Android system auto-backup (`allowBackup="false"`).

## 4. Google API Services User Data Policy
XveoNote's use and transfer to any other app of information received from Google APIs will adhere to the **Google API Services User Data Policy**, including the **Limited Use** requirements.

## 5. Data Retention & Deletion
- **Notes:** Deleted notes are moved to Trash and automatically purged after 30 days (or removed immediately via permanent delete / Empty Trash).
- **Google Drive Data:** You may revoke XveoNote's access and clear stored tokens anytime by tapping the Cloud icon → **Disconnect**, or via your [Google Account Permissions](https://myaccount.google.com/permissions). To delete the hidden backup file from your Google Drive, go to Google Drive → Settings → Manage Apps → XveoNote → Delete hidden app data.

## 6. Changes to This Policy
This Privacy Policy may be updated from time to time. Updates will be posted on this page with an updated effective date.

## 7. Contact
If you have questions about this Privacy Policy, contact: **xveons@gmail.com**.