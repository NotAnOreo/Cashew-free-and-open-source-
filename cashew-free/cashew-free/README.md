# Cashew Free

A free, open-source budget tracker inspired by Cashew. Log expenses, income and transfers between accounts, set budgets and savings goals, and see pie charts. Data stays on your device; export and import a JSON backup from the More tab.

## Get the APK (no Android Studio needed)
1. Create a free GitHub account and a new repository.
2. Upload every file in this folder (keep the `.github` folder).
3. Open the repo's **Actions** tab, choose **Build APK**, press **Run workflow**.
4. When it finishes (about 5 minutes), download **cashew-free-apk** from the run page, unzip it, and copy `app-debug.apk` to your phone.
5. Open it on the phone and allow "install unknown apps" when asked.

## Try it in a browser
Open `www/index.html` in any browser.

## Customise
All app code is in `www/index.html` (one file, no dependencies). Change the currency in More > Currency.

## Notifications and fingerprint
Daily reminders and upcoming-payment alerts use the Capacitor Local Notifications plugin, and fingerprint unlock uses the optional biometric plugin. Both are listed in `package.json`. If the APK build ever fails on the biometric plugin, delete that one line from `package.json` and the PIN lock still works.
