Rolling Wrench Diesel BA001 Fully Wired App

What this build fixes:
- Clean PWA install paths: manifest, start_url, scope, service worker, and icon paths all use ./ relative paths.
- Icons moved into /assets to match manifest and Apple touch icon.
- One shared app state using localStorage.
- All main buttons route to real screens.
- Time Clock, Schedule, Customers, Truck/VIN, OCR adapter, Parts adapter, Quotes, Invoices, Work Orders, Reports, and Settings are wired together.
- Invoice/quote supports labor, parts lines, taxes, signature pad, and print/save PDF through browser print.
- Backend-ready adapters included:
  POST /vin/decode
  POST /ocr/parse
  POST /parts/lookup
  Configure backend URL in Settings.
- Includes old seed XLSX databases in /data from Command Center build.

Phone install note:
If old Home Screen install shows a white screen, delete the old iPhone Home Screen icon, open this index.html from the deployed location, then Add to Home Screen again.

This is not a fake demo shell. It is a working local-first PWA foundation ready to connect Supabase, OCR, VIN, and parts APIs.
