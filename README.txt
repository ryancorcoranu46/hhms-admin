HHMS ADMIN PWA SHELL

This folder contains a small installable Progressive Web App shell for the
Hawk Hollow Admin Walkthrough app.

CURRENT APPS SCRIPT TARGET
https://script.google.com/a/macros/u-46.org/s/AKfycbwG8odMroHVuiXhsXNnGe44ngnVmfNpMfdXsv4SXPCMAM3OJOALW4rrS5iu36QK8UUJ/exec?view=mobile

FILES
- index.html
- manifest.webmanifest
- service-worker.js
- icon-180.png
- icon-192.png
- icon-512.png

HOSTING
Upload all six files to the root of a HTTPS static website such as GitHub Pages.

IMPORTANT
The shell loads the existing Apps Script mobile app in a full-screen iframe.
The Apps Script project must continue to use:
  .setXFrameOptionsMode(HtmlService.XFrameOptionsMode.ALLOWALL)

If Google authentication does not work inside the iframe on a particular
device, open the Apps Script URL directly once in Safari/Chrome and sign in,
then relaunch HHMS Admin.

IPHONE
1. Open the hosted shell URL in Safari.
2. Share -> Add to Home Screen.
3. Turn ON "Open as Web App".
4. Add.
The Guardians icon should be used and HHMS Admin will launch standalone.

ANDROID
1. Open the hosted shell URL in Chrome.
2. Menu -> Install app / Add to Home screen.
3. Install.
