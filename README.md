# ExpiryGuard – Manual Invoice Entry

A local-first pharmacy batch expiry and distributor-return tracker. No OCR, paid APIs, backend, or cloud database is used.

## Deploy on GitHub Pages
1. Extract this ZIP.
2. Upload the contents of this folder (index.html, manifest.webmanifest, sw.js, README.md) to the root of your GitHub repository.
3. In Settings → Pages, select Deploy from a branch, `main`, and `/(root)`.
4. Open the published HTTPS URL.

## Add an invoice
1. Open **Add invoice**.
2. Enter distributor, invoice number, and invoice date once.
3. Enter the first product's name, batch number, expiry month, quantity received, and pack size.
4. Choose **+ Add another product** for every additional product/batch on the same invoice.
5. Select **Save all products**. Every row becomes its own batch record, linked to the invoice details.
6. Product name, batch number and expiry month are required. MRP is not collected.

## Returns
When an item approaches expiry, open Returns or Batch register and select Physical check / update return. Enter the quantity physically counted in the shop; do not estimate it from sales. Then enter the quantity accepted/returned and status.

## Backup
Records are saved automatically in IndexedDB on the device when you press **Save all products**. You do not need to export a backup after every invoice. Export a JSON backup weekly and after a large data-entry session, and save it in a safe place such as Google Drive. Also export before clearing browser data, changing devices, or restoring another backup.

To restore, select the JSON backup and choose Validate and restore. Restore replaces the current records on that device. To move data to another phone, export on the first device and restore on the second. There is no automatic sync.

## Privacy and limitations
- Records stay in the browser storage on the device. GitHub Pages hosts only the app code; it does not receive the batch records.
- Clearing browser/site data or uninstalling the browser can remove local records.
- The app has no sales tracking and never estimates remaining stock.
- Reminder checks are manual when the app is opened; reliable scheduled background notifications are not guaranteed.
- Test with dummy records before relying on it for real pharmacy operations.
