# NEET Biology Hub

A tablet-friendly study app with exactly two learning areas:

1. **Chapter Guides** — the existing interactive five-chapter Biology guide.
2. **Question Papers & Mock Tests** — the existing 90-question timed mock paper.

## Android tablet installation

1. Open the published Pages URL in Chrome on the Android tablet.
2. Open Chrome's menu and choose **Install app** or **Add to Home screen**.
3. Launch NEET Biology Hub from the tablet's home screen. The service worker caches the study files for offline use after the first successful load.

## APK build

The GitHub Actions workflow named **Build Android APK** creates a debug APK from the same bundled web app. Open the repository's **Actions** tab, select the workflow run, and download the artifact named \`neet-biology-hub-apk\`. Extract the ZIP to get \`app-debug.apk\`.

This debug APK is suitable for personal testing and installation. It is not a Play Store release or a production-signed APK.

## Project structure

- \`docs/index.html\` — two-section app shell
- \`docs/guide.html\` — interactive chapter guide
- \`docs/mock.html\` — 90-question timed mock test
- \`docs/manifest.webmanifest\` and \`docs/sw.js\` — installable/offline web app
- \`capacitor.config.json\` — Android wrapper configuration
- \`.github/workflows/\` — GitHub Pages and Android build workflows
