# Privacy Policy for Tab-Pilot

**Last updated:** February 7, 2025

## Summary

Tab-Pilot stores all data locally in your browser. Google Drive sync is optional and uses a private app folder that no other application can access. We do not collect, track, or sell any user data.

## Data Collection

Tab-Pilot does **not** collect any personal data. The extension does not use analytics, telemetry, cookies, or any third-party tracking services.

## Data Storage

All data created by Tab-Pilot (workspaces, folders, saved tabs) is stored locally in your browser using Chrome's built-in storage API (`chrome.storage.local`). This data never leaves your device unless you explicitly enable Google Drive sync.

## Google Drive Sync (Optional)

If you choose to enable Google Drive sync:

- Tab-Pilot authenticates using Google's OAuth2 flow through Chrome's `identity` API.
- Your data is stored in Google Drive's **private application data folder** (`appDataFolder`). This folder is only accessible by Tab-Pilot — no other application or user can read it.
- The only Google account information accessed is your email address, which is displayed in the extension to confirm which account is synced.
- You can disable sync at any time, which stops all communication with Google Drive.

## Permissions

Tab-Pilot requests the following browser permissions:

| Permission | Purpose |
|---|---|
| `tabs` | Read tab titles, URLs, and favicons to display and save them |
| `storage` | Store saved workspaces, folders, and tabs locally |
| `contextMenus` | Add "Add to Tab Pilot" to the right-click menu |
| `sidePanel` | Show open browser tabs in a sidebar panel |
| `identity` | Authenticate with Google for optional Drive sync |
| `alarms` | Schedule periodic sync checks (every 5 minutes) |
| `nativeMessaging` | Optional file-based storage backend for advanced users |
| `host_permissions` | Read favicons and tab information from any page |

## Data Sharing

Tab-Pilot does **not**:

- Sell or transfer user data to third parties
- Use data for advertising or marketing purposes
- Use data to determine creditworthiness or for lending
- Transfer data for purposes unrelated to the extension's core functionality

## Data Deletion

- Uninstalling the extension removes all locally stored data.
- If you used Google Drive sync, you can delete the app data from your Google Account at [https://myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Open Source

Tab-Pilot is open source. You can review the complete source code to verify these privacy practices.

## Contact

If you have questions about this privacy policy, please open an issue on the project's GitHub repository.
