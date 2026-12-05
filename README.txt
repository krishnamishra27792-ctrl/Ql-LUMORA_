QL LUMORE - APP PACKAGE
=======================
Files
  index.html            the whole app
  manifest.webmanifest  app name, colours and icons
  sw.js                 makes the app load fast and work offline after the first visit
  icons/                app icons (logo C)

STEP 1 - Put it online (free, on Render)
  1. Create a new GitHub repository and upload everything in this folder (keep the icons folder).
  2. On render.com choose New > Static Site, pick that repository.
     Build command: leave empty.   Publish directory: .
  3. Open your Render link on a phone. It must start with https://

STEP 2A - Install it as an app (works today, no store)
  Android (Chrome): menu (3 dots) > Install app / Add to Home screen.
  iPhone (Safari):  Share button > Add to Home Screen.
  It opens full screen with the Ql Lumore icon, like a normal app.

STEP 2B - Make a real Android app file (APK / AAB)
  1. Go to pwabuilder.com and paste your Render link.
  2. Press Package for stores > Android. Download the zip.
  3. The zip has an .apk to install on phones for testing and an .aab to upload to Google Play.
  4. Google Play needs a developer account (one-time fee, about 25 USD).
  Keep the signing key file they give you. You need it for every update.

STEP 2C - iPhone App Store
  Needs a Mac with Xcode and an Apple developer account (about 99 USD a year).
  Most people start with Add to Home Screen first.

WHAT DOES NOT WORK YET OUTSIDE CLAUDE
  - Ask Lumo AI shows quick built-in tips only. Real AI answers need a small server that holds an AI key.
  - Accounts and progress are saved only on that one phone. Syncing across phones needs a backend (Firebase or Supabase).
  - Device lock sign-in (PIN, fingerprint, face, security key) only works from your https link or the installed app, not inside previews. It unlocks the app on that device. Real account security needs a backend.
  - Face detection uses the browser built-in detector (Chrome on Android). MediaPipe would make it work everywhere.

Founded by Krishna Mishra - a product of Qlevo
