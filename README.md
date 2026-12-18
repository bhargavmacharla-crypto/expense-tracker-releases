# Expense Tracker — releases

Current published version: **1.2**.

Download the latest signed Android app: [ExpenseTracker-1.2.apk](ExpenseTracker-1.2.apk)

The app reads `latest.json` to discover new versions. To ship an update, add the verified APK (the same signing key and a higher versionCode), then point `latest.json` at that APK. Do not update the manifest before the signed APK is available.
