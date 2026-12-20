Expenseo — audited BDT/SAR loan update

INSTALL / UPDATE
This is a static web app (PWA), not an Android APK. Extract the ZIP and publish the contents of Expenseo-main at your existing Expenseo hosting location. Keep the same website origin and browser profile to access existing local data. Do not clear browser storage or uninstall the old app. Before updating, export an encrypted backup in Settings and keep a second copy separately. Test the update and restore using a separate browser profile or device before relying on it. GitHub repository files alone do not contain your personal browser data.

DATA
The app stores data in IndexedDB on the device/browser, not in GitHub. No automatic cloud sync. People & Loans keeps BDT and SAR separate, and does not automatically change the SAR wallet, income, expenses or savings. Record a wallet movement separately if needed. Each loan has its own payment history. Export CSV is for viewing, not full restoration. Use Settings > Create private backup for a full encrypted backup; keep the password separately. Plain JSON backups are unencrypted.

RECOVERY
Settings > Recover previous local save restores the immediately preceding committed local state (after confirmation). It is on the same device and is NOT a substitute for external backups. Restore private backup replaces current data after confirmation. Import and merge rejects conflicting record IDs instead of silently overwriting. Keep periodic encrypted backups in two independent locations; verify a restore on a separate profile. Browser data deletion, device loss, private browsing, storage eviction and lost passwords can cause permanent loss.

AUDIT NOTES
Changes include serialized atomic IndexedDB writes, stale-tab conflict detection, visible storage failure warnings, previous-save recovery, backup validation, safer merge and independent currency calculations. A failed save requires exporting a backup and reloading; do not close the app before exporting. If two tabs conflict, back up both and reconcile manually. Automated JavaScript calculation/validation tests and syntax checks were run; a full real-device browser, offline, backup/restore and long-term durability test was not possible in the build environment. No software can guarantee zero bugs or 25-year storage. Test on your device before entering important data.
