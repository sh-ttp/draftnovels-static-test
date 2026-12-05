# DraftNovels — GitHub Pages static delivery test

This is a diagnostic-only static page. It does not contain the DraftNovels application, authentication, API, database, user content, or secrets. It downloads the original `hero-day.webp` test asset (305,048 bytes) and reports the number of bytes received and elapsed time.

## Publish on GitHub Pages

1. Create a **new public repository** named `draftnovels-static-test` in the GitHub account.
2. Upload the contents of this folder to the repository root: `index.html`, `README.md`, and the `assets/` folder.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for the Pages deployment to finish. The site URL should be `https://sh-ttp.github.io/draftnovels-static-test/` for the account used in this project.

## Test

Open the published URL on a phone:
- first on mobile data with VPN off;
- then on Wi-Fi with VPN off.

Tap **Проверить загрузку 305 КБ**. A successful result must show exactly `305 048 байт` and display the image. Also try the direct `hero-day.webp` link.

## Important

Do not upload the original DraftNovels ZIP or the full project to this test repository. The original archive contains local Wrangler state and `node_modules`; the local state may include private database data. This test repository intentionally contains only one static diagnostic page and two public image assets.

GitHub Pages is only a static-hosting test here. It does not host the Worker, D1, or authentication. Do not use this test page for accounts, passwords, user data, or production traffic.
