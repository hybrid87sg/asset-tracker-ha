# Changelog

## 0.3.1
- Sheet import fix: rows whose ID is stored as a number (shown as D001, L005, ...) were skipped; they are imported now
- Serial and IMEI typed in the separate columns are read; formula errors like #VALUE! are ignored

## 0.3.0
- Import the old Google Sheet from the web admin: upload the .xlsx, preview, then import

## 0.2.0
- Asset Scanner app can connect to the server: login, read and save assets, assign to teams/locations/people
- Scan source of each field (barcode, printed text, typed) is stored with the asset
- Duplicate serial and IMEI messages name the asset that already has them

## 0.1.0
- First version: web admin and API on port 8100, data stored in the add-on and included in backups
