# Quick Bill

A small Android billing app for 58mm Bluetooth thermal printers (made for the Shreyans SRS588).

- Shop name, address, phone and a bottom line, saved once
- Your product list with prices (add, edit, delete)
- Tick items, quantity starts at 1 with − / + buttons
- Optional customer name and WhatsApp number
- Subtotal, discount in ₹ or %, final total
- Print on the Bluetooth printer, or send the bill on WhatsApp
- Bill numbers go up by one each time you tap New bill

## Get the APK without installing anything (GitHub)

1. Create a new repository on github.com and upload every file and folder in this zip (keep the `.github` folder).
   If the `.github` folder doesn't upload, choose Add file > Create new file, name it `.github/workflows/build.yml` and paste in the contents of that file from this zip.
2. Open the repository's **Actions** tab. The "Build APK" job starts by itself and takes about 3–5 minutes.
3. Open the finished run, download **QuickBill-apk** under Artifacts and unzip it to get `app-debug.apk`.
4. Copy it to your phone and open it. Allow "Install unknown apps" when Android asks.

## Or build in Android Studio

Open this folder in Android Studio, let it sync, then choose Build > Build App Bundle(s) / APK(s) > Build APK(s).

## First use

1. Switch the printer on and pair it in the phone's Bluetooth settings (it shows as SRS588; PIN 0000 or 1234).
2. In the app: Shop → fill details. Products → add items. Printer → choose SRS588.
3. Tick items, set quantities, add a discount if needed, then Print or WhatsApp.

Note: the printer's built-in font is English only, so print product names in English. ₹ prints as "Rs".
