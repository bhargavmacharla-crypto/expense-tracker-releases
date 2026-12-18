# Expense Tracker — releases

Current published version: **1.3**.

Download the latest signed Android app: [ExpenseTracker-1.3.apk](ExpenseTracker-1.3.apk)

### Version 1.3
- Expense Tracker branding throughout.
- Edit existing expense amount, date, time and note.
- Include expense notes in Excel exports.

SHA-256: `81281f48aff7eaabb75c5c5a86eb023c1bbc34569f9b11b81c498dbe67109b9b`

The app reads `latest.json` to discover new versions. Always publish the matching signed APK and manifest together. Previous APKs are retained for reference.

### Version 1.4 — test candidate (not the automatic update)
- Optional Google Drive app-data backup and restore, plus manual backup and restore.
- Signed with the existing release key; build and automated tests passed. Physical-device Google authorization and backup/restore testing is still pending.
- Google OAuth testing is restricted to the approved test account.
- [ExpenseTracker-1.4.apk](candidates/ExpenseTracker-1.4.apk) · [Privacy notice](PRIVACY.md)
- SHA-256: `16ad52211969c1b4fda5b11fa4c2e9ffbd64243c85ef412b7f29ed9f848ac18d`

Install over your current app, without uninstalling it. Verify a successful backup before testing a reinstall. Version 1.3 remains the stable automatic update.
