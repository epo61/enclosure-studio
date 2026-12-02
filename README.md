# Enclosure Studio — installable web app

This folder is the complete app. Put it on any HTTPS web host and Android (and desktop Chrome / Edge) can install it as an app: own icon, full screen, works offline.

## Publish on GitHub Pages (free, permanent)

1. Sign in at https://github.com (create a free account if needed).
2. Click **+** (top right) → **New repository**. Name it `enclosure-studio`, choose **Public**, then **Create repository**.
3. On the empty repository page, click **uploading an existing file**.
4. Unzip `enclosure_studio_app.zip` on your PC. Drag **everything inside the folder** (`index.html`, `manifest.webmanifest`, `sw.js`, the `icons` folder, this README) onto the upload area. Click **Commit changes**.
5. Open **Settings → Pages**. Under *Build and deployment*: Source **Deploy from a branch**, Branch **main**, folder **/ (root)**, then **Save**.
6. After 1–2 minutes the page shows your address: `https://<your-name>.github.io/enclosure-studio/`

## Install on Android

1. Open that address in **Chrome** on the phone or tablet.
2. Tap **Install app** in the app header — or Chrome menu **⋮ → Install app** (on some phones: *Add to home screen*).
3. Start it from the new icon. After the first start it also works without internet.

## Publishing a new version

Upload the new `index.html` and `sw.js` to the same repository (**Add file → Upload files**, same names, **Commit changes**). Open apps then show an **Update ready** button; tap it to switch.

## Notes

- Exports (3MF, STL, BOM.txt) and *Save project* go to the phone's **Downloads** folder.
- Designs saved with *Save as…* and the autosave stay inside the installed app on that device.
- A public repository means anyone who has the link can use the app; nobody can change it but you.
