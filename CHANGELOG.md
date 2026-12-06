# Prado Service Tracker: version history

Each upload gets a new version number. A small fix adds a third number (1.6 to 1.6.1); a new feature moves the second number (1.6 to 1.7).
The number is set in two places that must match: `APP_VERSION` near the top of the script in `index.html`, and `version.json`.

## 1.6 (6 Dec 2026)
- The version number shows at the bottom of the app.
- When a newer version has been uploaded, a bar offers to reload into it.

## 1.5 (6 Dec 2026)
- The odometer shows the newest reading, not the highest ever saved, and warns when readings disagree.
- Sync from car asks before saving a result that's far from what's expected.
- The estimate stops adding km 14 days after the last reading.
- The driving average ignores rough service figures on round thousands.

## 1.4 (7 Nov 2026)
- Scanner counter calibration (it runs about 2% behind the dash) and clearer estimates.

## 1.3 (31 Oct 2026)
- Re-link the scanner when it differs from the dash by more than 1 km.

## 1.2 (25 Oct 2026)
- Sync from car over Bluetooth.

## 1.1 (25 Oct 2026)
- Remembers the open tab on refresh.

## 1.0 (25 Oct 2026)
- The app runs on its own site with its data in Supabase.
