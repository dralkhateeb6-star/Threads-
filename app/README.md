# Android app (Capacitor wrapper)

This folder wraps the game (the repo-root `index.html`)
into the Android app **Threads** (`com.athargames.threads`).
The game HTML is copied byte-for-byte; nothing inside it is changed.

- `scripts/sync-web.sh` (`npm run sync-web`) copies the HTML into `www/index.html`, plus PeerJS 1.5.4
  (`node_modules/peerjs`) and `web-extra/` (bundled Noto Naskh Arabic / Noto Serif fonts, and the app-only
  launch screen `app-intro.js` + `img/intro.jpg`). The app's copy is also always in night mode.
  It adds one `<script src="app-intro.js">` tag to the app's copy only; the repo's `index.html` is untouched.
- `android/.../OfflineAssetsWebViewClient.java` answers the Google Fonts and unpkg PeerJS requests
  from the bundled copies, so the game looks right and solo play works offline.
- `android/.../MainActivity.java`: keeps the screen awake; the Android back button taps the game's own
  "إلغاء / أخفِ البطاقة" or setup-screen "رجوع" button (never ends a running game). With neither, a second press
  within 2 s sends the app to the background (the game is autosaved).
- Portrait lock, dark (#16141b) window/status-bar background with light icons (SystemBars `DARK`).
- Icon and launch image: cut from the owner's design (`assets/`), then
  `npx @capacitor/assets generate --android`; the portrait launch images come from `assets/splash-portrait.png`.

CI: `.github/workflows/android.yml` builds the debug APK (artifact `Threads-debug-apk`) and, when
the four signing secrets exist, a signed release AAB + APK. `create-keystore.yml` makes the upload
keystore once. Arabic steps for the owner: `ANDROID-AR.md`.
