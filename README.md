# Expense Tracker — releases

Current published version: **1.4** (18 December 2026).

Download the latest signed Android app: [ExpenseTracker-1.4.apk](ExpenseTracker-1.4.apk)

### Version 1.4
- Optional Google Drive app-data backup and restore.
- Automatic backups and manual JSON backup and restore.
- Preserves expenses, categories, merchants and payment-account labels.
- [Privacy notice](PRIVACY.md).

SHA-256: `16ad52211969c1b4fda5b11fa4c2e9ffbd64243c85ef412b7f29ed9f848ac18d`

**Important:** Install over your current app, without uninstalling it. Build, automated tests and release-signature verification passed; Google Drive authorization and round-trip restore still require physical-device verification. Google OAuth is currently in testing mode, available only to the approved test account. Confirm a successful backup and save a manual copy before attempting any reinstall.

### Previous releases
- [Version 1.3](ExpenseTracker-1.3.apk) — Expense Tracker branding, editing existing expenses, notes in Excel exports.
- [Version 1.2](ExpenseTracker-1.2.apk)

The app reads `latest.json` to discover new versions. Always publish the matching signed APK and manifest together. Previous APKs are retained for reference.
