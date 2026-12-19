# Manikanta Borewells Bill App: Guide

**Version:** 64 (18-Dec-2026) · **Company:** Manikanta Borewells Pvt Ltd

This guide explains how the app works, how to update and look after it, what it can and cannot do on each device, and where to make future changes. Keep it in both GitHub repositories as `README.md`.

> **Never put the email key (SEND_KEY) in any file on GitHub.** The iPhone repository is public. The key lives only in the Google script and in each phone's Settings.

---

## Contents
1. [What the app does](#1-what-the-app-does)
2. [How it is built](#2-how-it-is-built)
3. [Screens and daily use](#3-screens-and-daily-use)
4. [How bills are calculated](#4-how-bills-are-calculated)
5. [Customers, payments and balances](#5-customers-payments-and-balances)
6. [Emails, Google Sheet and nightly reports](#6-emails-google-sheet-and-nightly-reports)
7. [Printing](#7-printing)
8. [Where data is stored and backups](#8-where-data-is-stored-and-backups)
9. [Device limits](#9-device-limits)
10. [Files and repositories](#10-files-and-repositories)
11. [How to release an update](#11-how-to-release-an-update)
12. [Settings and settings.properties](#12-settings-and-settingsproperties)
13. [Maintenance checklist](#13-maintenance-checklist)
14. [Troubleshooting](#14-troubleshooting)
15. [Future enhancements](#15-future-enhancements)
16. [Technical reference (for a developer)](#16-technical-reference-for-a-developer)
17. [Version history](#17-version-history)

---

<p align="center"><img src="docs/images/01-customers.png" alt="Customers screen" width="240"> <img src="docs/images/04-bore-entry.png" alt="Bore entry" width="240"> <img src="docs/images/08-payment-entry.png" alt="Payment entry" width="240"></p>

## 1. What the app does
- Records customers, bores drilled and payments received, on the phone at the site.
- Calculates each bill automatically: drilling slabs, casing, support casing, labour, extra charges and adjustments.
- Gives a bill as an image or PDF, a WhatsApp message and a thermal printer slip in English and Telugu.
- Keeps each customer's balance (billed minus received) and sends dues statements.
- Emails every saved bore and payment to the company Gmail, keeps a copy in a Google Sheet, and emails daily, weekly and monthly reports at 11:59 PM.
- Works in English and Telugu, and works offline. Emails go out when the phone is back online.

## 2. How it is built

| Part | Where it runs | Job |
|---|---|---|
| **App** (`index.html`, one file) | On each phone. Android runs it inside an APK; iPhone runs it from the Home Screen via GitHub Pages. | All screens, calculations and storage |
| **GitHub `borewell-bill`** (private) | GitHub | Holds the Android project. GitHub Actions builds the APK. |
| **GitHub `mb-bill`** (public) | GitHub Pages | Hosts the iPhone app at `https://<username>.github.io/mb-bill/MB-Borewell-Bill-iPhone/` |
| **Google Apps Script** "Borewell Email" | Google servers, account manikantaborewells3699@gmail.com | Receives bores and payments, sends emails, writes the Sheet, sends nightly reports, restores data |
| **Google Sheet** "Manikanta Borewells - Bores from app" | Google Drive | Central copy: `Bores` tab and `Payments` tab, from all phones |

The same `index.html` is used on both Android and iPhone. Make a change once and copy it to both.

## 3. Screens and daily use
The top row has three sections; each has its own tabs.

| Section | Tabs | Use |
|---|---|---|
| 👥 **Customers** (opens first) | + Add customer · Customers | Add customers (typed or from phone contacts on Android). See balances, filter by name, phone, place or status, open a customer to see bores and payments, add a bore or payment, statements, dues PDF by WhatsApp or email. |
| 🛠 **Bores** | Entry · Receipt · History · Reports | Enter a bore for a selected customer, print or share the bill, search and update past bores, reports by period or customer, customer bore statement PDF. |
| 💰 **Payments** | Entry · History · Reports | Record money or goods received, receipt PDF, WhatsApp text and thermal print, payment history, payment reports. |
| **Settings** (top right) | | Email status, storage and restore, theme, logo, UPI QR, rates and defaults, printer width, print language, phone code, goods items. |

### Customers
| Customers list | Customer details | Add customer |
|---|---|---|
| <img src="docs/images/01-customers.png" alt="Customers list" width="250"> | <img src="docs/images/02-customer-details.png" alt="Customer details with payments opened" width="250"> | <img src="docs/images/03-add-customer.png" alt="Add customer form" width="250"> |

### Bores
| Entry | Receipt | History | Reports |
|---|---|---|---|
| <img src="docs/images/04-bore-entry.png" alt="Bore entry" width="200"> | <img src="docs/images/05-bore-receipt.png" alt="Bore receipt" width="200"> | <img src="docs/images/06-bore-history.png" alt="Bore history" width="200"> | <img src="docs/images/07-bore-reports.png" alt="Bore reports" width="200"> |

### Payments and Settings
| Payment entry | Payment history | Payment reports | Settings |
|---|---|---|---|
| <img src="docs/images/08-payment-entry.png" alt="Payment entry" width="200"> | <img src="docs/images/09-payment-history.png" alt="Payment history" width="200"> | <img src="docs/images/10-payment-reports.png" alt="Payment reports" width="200"> | <img src="docs/images/11-settings.png" alt="Settings" width="200"> |

Tap the language button in the header to switch everything to Telugu:

<img src="docs/images/12-telugu.png" alt="App in Telugu" width="250">

> Screenshots are taken with sample data on a computer. Where Telugu shows as boxes, it is only because that computer has no Telugu font; phones show it properly.

**A normal day**
1. Customers → pick the customer, or add one.
2. Tap **+ Add bore**, fill in depth, size, casing and bore village, then **Save & receipt**. The bore is emailed automatically.
3. Print or share the bill.
4. When the customer pays, tap **+ Add payment** and save. The receipt is emailed automatically.
5. At 11:59 PM the reports arrive in Gmail.

### Bill from bore logs
The drillers fill the **Bore Log app** first. Its logs are saved in the "Bore Logs" tab of the same Google Sheet. The Bill app can read them (read only) and turn one into a bill:
1. Bores → Entry → **📋 Bill from bore logs**.
2. Choose **From date** and **To date** (today by default) and tap **⤓ Load bore logs**. Bores already billed are hidden unless you untick **Hide bores already billed**.
3. Tap **Bill this bore →** on the bore you want to bill.
4. The bill fills in with the **same Borewell ID** as the bore log, the date, customer (matched by phone or name in the customer list; a new customer is added if not found), bore village, depth, casing (Company, Customer or Both from the company/customer casing feet), support casing (set to Company) and filter casing (as an extra charge: pipes × **Filter casing ₹ per pipe** from Settings, or type it if the rate is 0). Rates come from Settings, as for any new bill.
5. **No phone in the bore log?** The customer form opens by itself (or tap **📞 Add phone** under the customer). Type the number or tap **📇 Pick from phone contacts** (Android), then **Save**; you go straight back to the bill. If the bore log has no customer at all, the **Add customer** form opens the same way. The phone is saved in the customer list, so next time it fills in automatically.
6. Pick the **diameter**, check the yellow note at the top for anything to fill, then tap **Save & receipt**. The bore now shows **Billed ✓**.

<img src="docs/images/19-bill-from-bore-logs.png" alt="Bill from bore logs" width="250">

**Rules**
- A customer is required for every bore and payment. Name and phone are required for a customer, and a phone number can belong to only one customer.
- The bore village (where drilled) is separate from the customer's home village.
- Customer type is **Normal** or **Agent**; it sets the jump rate.
- **Update** on a saved bore or payment re-saves it with the same ID, and the email subject starts with `UPDATED`.
- **Delete** removes it from the phone and the Google Sheet, and sends a `DELETED` email with its CSV.

## 4. How bills are calculated
Default values come from Settings (`settings.properties`); a saved bill keeps the rates it was made with, so past totals never change.

| Item | Rule (defaults) |
|---|---|
| Drilling | First **300 ft** at the drill rate (6.5″ ₹95/ft, 8″ ₹110/ft). Every further **100 ft** slab adds the jump rate: Normal **+₹10/ft**, Agent **+₹5/ft**. |
| Casing size | 6.5″ bore uses 7″ casing; 8″ bore uses 10″ casing |
| Casing by Company | Company rate (7″ ₹450, 10″ ₹650 per ft) |
| Casing by Customer | Handling rate (7″ ₹100, 10″ ₹150 per ft) |
| Casing by Both | Customer feet at customer rate + remaining feet at company rate |
| Failed | Failed-casing rate (7″ ₹120, 10″ ₹160 per ft); marked FAIL |
| Support casing | Company ₹350/ft or Customer ₹80/ft, or None |
| Labour | ₹1,000 per bore (editable) |
| Total | Drilling + casing + support + labour + extra − adjustment |

**Bill image and customer statement:**

<img src="docs/images/18-bill-image.png" alt="Bill image" width="320"> <img src="docs/images/17-customer-bore-statement.png" alt="Customer bore statement PDF" width="520">

Agreed rates typed on the Entry screen (shown in yellow) override the defaults for that bore.

**IDs**
- Bore: `BW-YYMonDD-N`, for example `BW-26Dec18-3`.
- Payment: `PAY-YYMonDD-N`.
- With a phone code set, the code goes before the number: `BW-26Dec18-A3`, `PAY-26Dec18-B1`.

## 5. Customers, payments and balances
- **Balance = all bore bills − all payments** for that customer, matched by the last 10 digits of the phone.
- Payment types: Cash, UPI, Bank transfer, Cheque, Goods / items. Goods are diesel, casing pipes and similar, recorded at their value; the item list is set in Settings.
- A payment can be linked to one bore (optional). The bore then shows paid and due.
- Editing a customer's name or phone updates all their bores and payments.
- A customer with bores or payments cannot be deleted.
- **Settle up:** when a customer pays a little less (or rounds down) and you want to close the account, open the customer and tap **🤝 Settle up**. Enter the final payment (if any), how it was paid and a note. The app saves the payment plus a **Settle-up discount** for the rest, so the balance becomes ₹0. Both are emailed (`PAYMENT ...` and `SETTLE-UP ...`). The discount is **not** counted as money received in reports; it shows in its own "Settle-up discount" column, and in the customer balances CSV.
- Dues PDF: page 1 lists every selected customer with billed, paid and balance; then each customer's account with a running balance.

**Dues PDF example:**

<img src="docs/images/16-dues-pdf.png" alt="Dues PDF" width="700">

## 6. Emails, Google Sheet and nightly reports
All emails go **only** to `manikantaborewells3699@gmail.com` (set in the script as `TO_ADDRESS`).

| Event | Subject example | Attachments |
|---|---|---|
| Bore saved | `BW-26Dec18-1 \| Ravi Kumar \| 420 ft \| 60 ft \| PASS \| ₹85,400` | Bill PDF, thermal PDF (English + Telugu), CSV |
| Payment saved | `PAYMENT PAY-26Dec18-1 \| Ravi Kumar \| UPI \| Paid ₹50,000 \| Balance ₹35,400` | Receipt PDF, thermal PDFs, CSV |
| Updated or deleted | starts `UPDATED` or `DELETED` | CSV |
| Dues sent from Customers | `DUES 18-Dec-2026 \| ...` | Dues PDF, balances CSV |
| **Daily report** (every night 11:59 PM IST) | `Day/రోజు ... \| Bores \| Drilling \| Casing \| Pass \| Fail \| ₹` | English PDF, Telugu PDF, day CSV, **all-bores backup CSV** |
| **Daily payments report** | `Payments/చెల్లింపులు Day/రోజు ...` | English PDF, Telugu PDF, day CSV, **all-payments backup**, **customer balances CSV** |
| Weekly (Sunday, Mon–Sun) and Monthly (last day of month) | Same style with `Week` or `Month` | English PDF, Telugu PDF, CSV |

| Weekly bore report email | Weekly payment report email |
|---|---|
| <img src="docs/images/14-weekly-bore-report-email.png" alt="Weekly bore report email" width="420"> | <img src="docs/images/15-weekly-payment-report-email.png" alt="Weekly payment report email" width="420"> |

**Script switches** (top of the script): `REPORT_LANGUAGE` (`both`, `en` or `te`), `DAILY_FULL_BACKUP`, `SEND_EMPTY_DAILY`, `REPORT_TIME`.

**How emails leave the phone**
- Each save is put in a queue on the phone. The queue is sent when the phone is online and retried when the app reopens.
- Settings shows the number waiting, and **Send waiting emails now** sends them straight away.

**Gmail labels (suggested filters)**

| Label | Subject filter |
|---|---|
| Borewell/Bore bills | `(PASS OR FAIL) -Bores` |
| Borewell/Daily reports | `Day Bores Drilling` |
| Borewell/Weekly reports | `Week Bores Drilling` |
| Borewell/Monthly reports | `Month Bores Drilling` |
| Borewell/Payments | `PAYMENT Paid Balance` |
| Borewell/Settle-ups | `SETTLE-UP Discount` |
| Borewell/Payment reports | `Payments Count Total` |
| Borewell/Dues | `DUES` |

## 7. Printing
| Way | Android | iPhone |
|---|---|---|
| Bluetooth thermal printer (58 mm or 80 mm, ESC/POS) | Yes. Pick the paired printer. | No (Apple does not allow it) |
| Telugu thermal slip | Yes, printed as a picture (5–10 s slower) | Use the thermal PDF from the email |
| Print through the phone (A4 / AirPrint) | Yes | Yes |
| RawBT app | Yes | No |

**Thermal slip (58 mm):**

<img src="docs/images/13-thermal-print.png" alt="Thermal printer slips" width="500">

- Print language (Settings): English + Telugu (two slips), English only, or Telugu only.
- Paper width: "Printer characters per line" 32 = 58 mm, 48 = 80 mm.

## 8. Where data is stored and backups

| Copy | Updated | How to get it back |
|---|---|---|
| Phone storage | Instantly | (this is the working copy) |
| Google Sheet (`Bores`, `Payments`) | On every save, update or delete | Settings → **Restore bores & payments from Google Sheet** |
| Google Sheet (`Settings` tab) – **master copy of rates and company details** | You edit the **Value** column in the Sheet (one way: Sheet → phones; phones never write here) | Settings → **Load latest settings from Google Sheet** (shows what will change first). Email link and key, auto-email, phone code and printer width stay per phone. Run `setupSettingsSheet` once in the script to create the tab. |
| Gmail nightly backup CSVs | Every night | Bores → History → Import bills from CSV; Payments → History → Import payments from CSV |
| Your own CSV exports | When you export | Same import buttons; Customers has Import customers (CSV) |

Importing never creates duplicates. Records with the same ID are updated only if you choose OK.

## 9. Device limits

| Limit | Value | What to do |
|---|---|---|
| Phone storage for the app | **Large storage (IndexedDB), about 100 MB** used by the meter; phones usually allow more | About 640 KB holds 305 bores, 60 customers and 20 payments, so a phone holds roughly **40,000+ bores** (many years). If a phone cannot use large storage, Settings shows "Large storage not available" and the old 5 MB limit (about 2,000 bores) applies. |
| Storage warning | Meter turns orange at 70% and red at 85% | Export CSVs and keep the Google Sheet as the archive |
| Gmail sending | About **100 emails a day** (free Gmail) | Normal use is 10–20 a day. The script's /exec page shows emails left today. |
| Apps Script run time | 6 minutes per run | Nightly reports run well within this |
| Google Sheet | 10 million cells | Many years of data |
| Android | Android 8 or newer; Android 10 or newer to save PDFs to Downloads | |
| Android APK | Debug-signed (built by GitHub) | A new build may say "App not installed". Uninstall, install and Restore. |
| iPhone | iOS 16.4 or newer recommended; must be opened from the **Home Screen** icon | Data opened in a normal Safari tab is separate and can be cleared by Safari |
| iPhone | No Bluetooth printing and no contacts picker | Use PDFs and type customers |
| Two phones | Each phone has its own data; the Sheet combines them | Set **Phone code for IDs** (A, B) so IDs never clash. Each phone's Customers screen shows only that phone's records; the nightly balances CSV covers all phones. |
| Offline | Everything works offline; emails wait | Open the app with internet at least once a day |

## 10. Files and repositories

**`mb-bill` (public, iPhone)** in folder `MB-Borewell-Bill-iPhone/`:
- `index.html`: the app
- `sw.js`: offline cache. Its version must change with every update, for example `mb-bill-v59`.
- `manifest.webmanifest`, `icon-180.png`, `icon-192.png`, `icon-512.png`: Home Screen app
- `settings.properties`, `logo.png`, `upi-qr.png`: default settings, logo and QR
- `README.txt`, `README.md`, and `docs/images/` (pictures for this guide)

**`borewell-bill` (private, Android)** in folder `ManikantaBorewellsBill/`:
- `app/src/main/assets/`: `index.html`, `settings.properties`, `logo.png`, `upi-qr.png`
- `app/src/main/java/com/manikanta/borewells/MainActivity.java`: the bridge for printer, contacts, dialler, sharing and files
- `app/src/main/AndroidManifest.xml`, `app/src/main/res/mipmap-*/ic_launcher.png`
- `.github/workflows/build-apk.yml`: builds the APK
- `README.md` and `docs/images/`

**Google:** script project "Borewell Email" (`Borewell-email-script.gs`), deployment "v2 reports", and the Sheet.

## 11. How to release an update
Always in this order:
1. **Google script** (if changed):
   - Paste the code and put `SEND_KEY` back.
   - Go to **Deploy → Manage deployments → pencil → Version: New version → Deploy**.
   - **Never use "New deployment"**: it creates a new link and every phone stops emailing.
2. **iPhone:**
   - Raise the number in `sw.js` (`mb-bill-vNN`).
   - Upload the files into `mb-bill/MB-Borewell-Bill-iPhone/` and wait for the Pages build (green tick).
   - On the phone, close and reopen the app twice.
3. **Android:**
   - Upload `index.html` (and any other changed files) to `assets/` and commit.
   - Download the APK from Actions and install it.
4. **Check:** Settings shows the new **App version** on each phone, and the script's /exec page shows its `version`.

Raise `APPVER` in `index.html` and `SCRIPT_VERSION` in the script for every release.

## 12. Settings and settings.properties
- Settings can be changed on the phone (Settings → Save settings).
- `settings.properties` holds the defaults shipped with the app: company details, rates, labour, extra and discount reasons, theme, print width and language, goods items, email link and auto-email.
- **Best way to change rates for all phones:** edit the `Settings` tab in the Google Sheet, then tap **Load latest settings from Google Sheet** on each phone.
- Defaults are applied on first install, or when `version=` in the file is raised, or with **Reload defaults from settings file**.
- `mailKey` must stay empty in this file.

## 13. Maintenance checklist

**Weekly (2 minutes)**
- Settings says "All saved bores and payments have been emailed".
- The storage meter is green.
- The /exec page shows `reportsOn: true`, and `boresInSheet` matches your bore count.

**Monthly**
- Export bores, payments and customers as CSV and save them to OneDrive.
- Check the Gmail labels are filling correctly.

**Each January**
- Export everything and rename the Google Sheet with the year (the script creates a fresh one if the old one is removed from the script's properties; otherwise it keeps adding to the same Sheet).
- On phones close to full, start fresh: reinstall, then Restore only if you need old data on the phone.

**When rates change**
- Change them in Settings on each phone, or in `settings.properties` with a higher `version=`. Old bills are not affected.

**Security**
- Keep `SEND_KEY` private and change it if a phone is lost: update the script, then every phone's Email key.
- The script only ever emails `TO_ADDRESS`.

## 14. Troubleshooting

| Problem | Fix |
|---|---|
| "wrong email key" | Phone key must match `SEND_KEY` exactly |
| Emails waiting and not sent | Check internet, then Settings → Send waiting emails now. Check the link ends in `/exec` and Who has access = Anyone. |
| New feature missing in emails | Script not republished: Manage deployments → New version |
| /exec page fails with "unable to open the file" | Remove `/u/1/` from the link or use an Incognito window |
| iPhone shows the old version | Check `sw.js` number was raised, close and reopen twice, or remove and re-add the Home Screen app, then Restore |
| Android "App not installed" | Uninstall the old app, install, then Restore or import CSV |
| Android build red | Usually files in the wrong folder or loose icons in `res/`. Send the red error lines to the developer. |
| Telugu letters as boxes in a PDF | Phone font issue; the English PDF is always attached |
| Printer prints nothing for the Telugu slip | Printer may not support pictures; set print language to English |
| Customer balance looks wrong | The phone only knows its own records; check the nightly balances CSV, or Restore to bring in the other phone's data |

## 15. Future enhancements
Ideas, roughly in order of value, with where the change goes:

| Idea | Where |
|---|---|
| One shared customer list across phones (sync customers through the Sheet) | App + script (new `Customers` tab) |
| SMS or WhatsApp reminder for dues on a schedule | Script (time trigger) |
| Expenses module (diesel, salaries, spares) to get profit per day or month | App new section + script `Expenses` tab |
| Vehicle and rig log (hours, diesel, maintenance due) | App new section |
| GST invoice format with GSTIN, HSN and tax lines | App bill and PDF |
| Photos of the site or bore attached to the bill | App (needs more storage; upload to Drive) |
| GPS location of each bore | App (phone location permission) |
| Owner dashboard in Google Sheets or Looker Studio | Sheet only, no app change |
| Signed Android release (no "App not installed") | GitHub workflow with a keystore stored as a secret |
| Login PIN on the app | App |

When asking a developer or AI assistant for a change, share this guide, the current `index.html` and `Borewell-email-script.gs`, and say which version you are on.

## 16. Technical reference (for a developer)

**Phone storage**
- Bores, payments and customers (`mbHistory`, `mbPayments`, `mbCustomers`) are kept in **IndexedDB** database `mbData`, store `kv`. A small loader at the top of `index.html` reads them before starting the app (the app script is the `<script type="text/x-app" id="appjs">` block). Older data in localStorage is moved across automatically.
- `mbSettings`: settings
- `mbMailQ`, `mbMailErr`: email queue and last error
- `mbLang`, `mbPrinter`, `mbPropsVer`

**Requests to the script** (POST, JSON, must include `key`). The `type` field selects the action:

| type | Action |
|---|---|
| (none) | Email a bore, save it to `Bores` |
| `payment` | Email a payment, save it to `Payments` |
| `delete` / `paydelete` | Remove a row, send the DELETED email |
| `sync` / `paysync` | Bulk save, no email |
| `dues` | Email the dues PDF |
| `export` | Return all bores and payments as CSV (Restore) |
| `setload` | Return the settings from the `Settings` tab (read only) |

A GET on `/exec` returns status: version, emails left, reportsOn, boresInSheet, paymentsInSheet.

**Triggers**
- `bookTonight` runs daily between 10 and 11 PM IST and books `nightlyReports` at 23:59.
- Run `setupReports` once to create them.
- Test functions: `testDailyReport`, `testWeeklyReport`, `testMonthlyReport`, `testPaymentReports`.

**CSV columns**
- Bores (31 columns, matching the Borewell Business Manager workbook): Borewell ID, Date, Job No, Customer, Location, Diameter, Depth, Casing By, Total Casing Depth ft, … Customer Name, Phone, Customer Type, Drill Rate, Jump Rate, Extra, Extra For, Discount, Discount For.
- Payments: Payment ID, Date, Customer Name, Phone, Borewell ID, Village, Received As, Item, Quantity / Details, Amount, Reference No, Notes, Saved At.
- Customers: Customer Name, Phone, Village, Customer Type, Notes, Added On.

**Android bridge (`window.AndroidPrinter`)**
- `listPrinters` and `print`: Bluetooth printing
- `systemPrint`
- `shareText`, `shareFile`, `shareImage` and `sharePdf`: share text, CSV files, images and PDFs (PDFs are saved to Downloads)
- `pickContact`: phone contacts picker
- `dial`: opens the dialler
- `copyText`: copies to the clipboard

**Testing before release**
- Check the app's script for syntax errors.
- Open it in Chrome at phone width (360 px) in English and Telugu.
- Import the sample CSV of 305 bores and check that totals match, and that export then import gives the same counts.

## 17. Version history (main points)

| Version | Changes |
|---|---|
| up to 41 | Billing, receipts, WhatsApp, Bluetooth print, Telugu, themes, history, reports, statements, CSV import and export |
| 42–47 | Automatic emails, Google Sheet, nightly daily, weekly and monthly reports in English and Telugu, full backup CSV, delete sync, thermal PDFs, Telugu thermal printing |
| 48–50 | Payments (entry, history, reports), customer summary, dues PDF by WhatsApp or email, phone filter |
| 51–56 | Customers first, customer master with contacts, customer dropdown in bore and payment entry, Normal/Agent, separate bore village, customer details with collapsible lists, payments in bore statement |
| 57–59 | Audit fixes, storage meter, Restore from Google Sheet, phone code for IDs, version number, header and Settings button tidy-up |
| 64 | Settle up: close a customer's balance with a final payment and a settle-up discount |
| 65 | Bill from bore logs: load the Bore Log app's logs from the Google Sheet by date and turn one into a bill (script 66) |
| 66 | Add a missing customer or phone number while billing (📞 Add phone, pick from contacts, back to the bill) |
| 67 | Phone storage: "Room for about … more bores" now counts only bore and payment data (the logo and QR pictures no longer shrink the estimate) |
| 63 | Reset filters button on Customers, Bore History, Bore Reports, Payment History and Payment Reports |
| 61–62 | Settings tab in the Google Sheet as the master copy; phones load it one way |
| 60 | Large storage (about 20 times more room); Android internet permission fixed (emails now send) |
