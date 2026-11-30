JAPANESE FLASHCARDS — iOS + ANDROID PWA

FILES
- index.html: the flashcard app
- manifest.webmanifest: install information for phones
- sw.js: offline app shell cache
- icons/: Home Screen icons

IMPORTANT
The app must be hosted on an HTTPS website to install as a PWA and use its service worker/offline cache. Opening index.html directly from the Files app is not the supported installation method.

DEPLOY
Upload the CONTENTS of this folder (not just the ZIP) to any static HTTPS host. Keep the folder structure unchanged. Then open the hosted URL in:
- iPhone/iPad: Safari > Share > Add to Home Screen
- Android: Chrome > menu > Install app (or Add to Home screen)

VOCABULARY STORAGE
Cards are stored on the device in IndexedDB, with LocalStorage as a fallback. Data is local to each browser/device and is not automatically synced between iPhone, Android, or PC. Export/import and cloud sync are not included in this version.
