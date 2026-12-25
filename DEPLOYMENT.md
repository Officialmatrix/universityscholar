# University Scholar — website deployment

## Website build
This is a static website/PWA. The site entry point is `index.html`. Keep the folder structure intact, especially `manifest.webmanifest`, `sw.js`, `icons/`, and `.well-known/`.

### Deploy with Netlify
1. Create a Netlify account and choose **Add new site → Deploy manually**.
2. Upload the contents of this folder (or connect a Git repository containing these files).
3. Netlify will serve the site over HTTPS. Add a custom domain in **Domain management** if you own one.
4. Test the homepage, `/manifest.webmanifest`, `/privacy-policy.html`, and `/.well-known/assetlinks.json`.

The included `netlify.toml` sets the publish directory and basic response headers. Other static hosts can also be used; configure the site root to this folder and enable HTTPS.

## Install as a phone app (PWA)
After deployment over HTTPS, open the site in Chrome on Android and use **Install app** or **Add to Home screen** when offered. This installs the web app; it is not yet a Google Play Store release.

## Google Play Android package (next stage)
A Play Store Trusted Web Activity package needs the final HTTPS website URL, a permanent Android application ID (for example `com.example.universityscholar`), and a signing key. After the site is hosted, initialize Bubblewrap against the live `manifest.webmanifest`, build the Android App Bundle, then replace the placeholders in `.well-known/assetlinks.json` with the final package ID and signing-certificate SHA-256 fingerprint. Keep the signing key and passwords backed up securely.

Do not submit to Google Play until the demo authentication and in-memory data have been replaced with working backend services, and the privacy policy and Play data-safety declarations accurately describe the production app.

## Production work still required
- Backend authentication and account recovery.
- Persistent database for profiles, resources, follows, and messages.
- Secure file storage and upload validation.
- Abuse reporting, moderation, and account deletion workflows.
- A complete privacy policy with the operator's real contact details and actual data practices.
- Google Play listing assets, testing, and policy declarations.
