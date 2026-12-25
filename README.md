# ExpiryGuard PWA

A local-first Android-friendly prototype for batch expiry and distributor return tracking.

## Run / install
1. Upload `index.html`, `manifest.webmanifest`, and `sw.js` to a static HTTPS host (for example, a GitHub Pages repository).
2. Open the HTTPS site in Chrome on the Android phone.
3. Use Chrome menu -> Add to Home screen / Install app.
4. Add a test batch and verify the details before entering real records.

## Important limitations in this first prototype
- Records are stored in the browser's IndexedDB on this device. They do not sync between devices. Export JSON regularly and save it to Google Drive; restore it on the same or another device when needed.
- OCR uses Tesseract.js loaded from a CDN, so invoice reading requires internet. OCR only provides raw text; the current prototype deliberately requires manual entry/verification of every structured field and does not guess product or batch details.
- Browser/PWA notifications are not guaranteed to run at exact scheduled times when the app is closed. Open the app and use “Check reminders now”; for reliable daily background notifications a native Android wrapper or a separate scheduled service is needed.
- Expiry month is recorded as YYYY-MM. The alert calculation uses the first day of that month as the conservative reference date. Validate this policy against distributor return terms.
- Quantity received is informational only. No sales or stock balance is calculated. At return time, enter physically checked quantity available and accepted/returned quantity.
- This is a prototype, not a regulated pharmacy inventory system. Test with dummy data and keep separate records until the workflow is proven.

## Backup
Use Backup -> Download backup file. Save the JSON file to Google Drive. Restore replaces current records after validation and confirmation.
