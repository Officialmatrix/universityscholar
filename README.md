# University Scholar: Google Play package

## What is in this folder
- index.html: the app
- manifest.webmanifest: name, colours and icons used when the app is installed
- sw.js: lets the app open offline
- icons/: app icons (192 px, 512 px, and a maskable version for Android)
- .well-known/assetlinks.json: links your website to the Android app (fill in after signing)
- privacy-policy.html: required by Google Play (fill in the placeholders)

## Steps
1. Get a domain with HTTPS hosting (for example Netlify, Vercel, or GitHub Pages with a custom domain). Upload everything in this folder to the site root, keeping the .well-known folder.
2. Open https://YOUR-DOMAIN/manifest.webmanifest to check it loads. In Chrome, open DevTools, go to Lighthouse, and run the Progressive Web App audit. Fix anything it lists.
3. Create a Google Play Console developer account ($25 one-time fee). Google requires new personal accounts to run a closed test with at least 12 testers for 14 days before public release. Check the current rules in Play Console.
4. Install Node.js 18 or newer and Java 17. Then run:
   npx @bubblewrap/cli init --manifest https://YOUR-DOMAIN/manifest.webmanifest
   npx @bubblewrap/cli build
   Bubblewrap asks for an app package name (for example com.yourname.universityscholar) and creates a signing key. Keep the key file and its passwords safe. If you lose them, you cannot update the app.
5. Get the SHA-256 fingerprint of your signing key:
   keytool -list -v -keystore android.keystore
   Put it into .well-known/assetlinks.json, replacing the placeholders (including the package name), and upload the file again.
6. In Play Console, create the app and upload app-release-bundle.aab. Then fill in the store listing (512 px icon, phone screenshots, short and full descriptions), the privacy policy URL, the data safety form, the content rating, the target audience, and app access instructions with a test email and password for reviewers.
7. Submit for review.

## Before you submit
The sign-in screen accepts any valid-looking email with an 8-character password, and uploads, messages and follows reset when the page reloads. Google may reject apps with fake sign-in or features that do not work. Add real accounts and a backend (for example Firebase Authentication and Firestore) before you submit.
