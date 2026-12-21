KiranaBill Offline PWA — Ready to Upload Bundle
==============================================

Files included:
- index.html      (Complete POS app with manifest + service worker wired in)
- manifest.json   (App name, theme color, standalone display & icons)
- sw.js           (Cache-first offline Service Worker)
- icon.svg        (Scalable vector app icon)
- icon-192.png    (Android / PWABuilder 192x192 icon)
- icon-512.png    (Android / Play Store 512x512 icon)

How to Deploy (Free, 2 minutes):
1. Netlify Drop (app.netlify.com/drop): Extract this ZIP and drag the folder onto the page.
   OR Cloudflare Pages / GitHub Pages: Upload all files into the root folder.
2. Open the live HTTPS link once in Chrome on your phone.
3. Tap "Add to Home Screen / Install App" -> KiranaBill installs offline!

How to Make an Android .APK:
- Paste your live HTTPS URL into https://www.pwabuilder.com/ -> Package for Stores -> Android.
- Download the .apk (for direct WhatsApp install) or .aab (for Google Play Store).

Note: When you update index.html later, change CACHE_NAME in sw.js from
"kiranabill-offline-v1" to "kiranabill-offline-v2" so existing users auto-update.
