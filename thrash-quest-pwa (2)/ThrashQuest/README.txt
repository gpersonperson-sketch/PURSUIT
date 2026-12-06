PUT YOUR GAME ON THE META QUEST STORE

This folder is your game as a website that Meta can wrap into a Quest app (a PWA).
Meta turns it into a real signed .apk with its free Bubblewrap tool. The game still loads from the website you host it on.

STEP 1 - Host this folder
Upload every file in this folder (index.html, the data1.js, data2.js... files, the icons, manifest, sw.js and the hidden .nojekyll file) to a free HTTPS web host.
Your game data is split into data files that are each under 25 MB, so GitHub website upload accepts them.
Easy free options: Vercel (you get https://NAME.vercel.app), or GitHub Pages using a repository named YOURUSERNAME.github.io (it must have that exact name so the site sits at the root of the domain).
The site must be at the ROOT of its domain, because Meta checks https://YOURDOMAIN/.well-known/assetlinks.json.
Open https://YOURSITE/manifest.webmanifest in a browser. It must show text starting with {"name": ...
Open https://YOURSITE/index.html in the Meta Quest Browser and check the game works in VR.

STEP 2 - Make the app page
Go to the Meta Developer Dashboard (developers.meta.com), create an account, and create an app (Meta Horizon Store).

STEP 3 - Make the APK on your computer
1. Install Node.js 18 or newer.
2. Run: npm install --global @meta-quest/bubblewrap-cli
3. Make an empty folder, open a terminal in it and run:
   bubblewrap init --manifest=https://YOURSITE/manifest.webmanifest --metaquest
4. When it asks for the app mode, pick immersive (launches straight into VR).
5. Pick a unique package name (example com.yourname.mygame). Every update must use the same one.
6. Let it create a signing key, and KEEP that key and its passwords safe. You need them for every update.
7. Run: bubblewrap fingerprint add <the SHA-256 fingerprint it shows you>
   Then upload the assetlinks.json file it creates to https://YOURSITE/.well-known/assetlinks.json
   If this file is missing or wrong, the immersive app will not start.
8. Run: bubblewrap build
   You get app-release-signed.apk in that folder.

STEP 4 - Test it on your headset
Turn on Developer Mode on your Quest, connect it with USB and run:
   adb install app-release-signed.apk

STEP 5 - Publish
Upload the APK to your app in the Meta Developer Dashboard (use the Alpha channel first), add the store images and details, and submit it for review.
Your app must follow Meta policies and its VR checks (VRCs), including a quick startup time. Raise the version code every time you upload a new build.

NOTES
- Because the app opens your website, changes you upload to the website show up in the app without a new APK.
- Multiplayer needs your relay server to stay online.
- Meta changes its rules sometimes. The current steps are at developers.meta.com/horizon/documentation/web/pwa-packaging/
