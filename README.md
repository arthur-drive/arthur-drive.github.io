# 中文

## arthur-drive.github.io

阿舍雲的網域根目錄，只放 Android App Links 的驗證檔 `/.well-known/assetlinks.json`：在手機上點 `https://arthur-drive.github.io/arthur-drive-web/#…` 的網址時，Android 先來這裡確認阿舍雲端硬碟 App（`io.github.arthur_drive.arthur_drive_app`）確實是這個網域的，才會直接打開 App。網頁本身在 [arthur-drive-web](https://github.com/arthur-drive/arthur-drive-web)。

- `sha256_cert_fingerprints` 是 App 正式版簽章金鑰的 SHA-256（`keytool -list -v` 印出的那一行）。換金鑰時要一起改。
- Jekyll 預設略過點開頭的資料夾，所以 `_config.yml` 寫了 `include: [.well-known]`。
- 設定：repo 的 Settings → Pages，Source 選 Deploy from a branch、`main`、`/ (root)`。打開 `https://arthur-drive.github.io/.well-known/assetlinks.json` 看得到內容就好了。

---

# English

## arthur-drive.github.io

The domain root of arthur-drive. It holds only the Android App Links verification file `/.well-known/assetlinks.json`: when a `https://arthur-drive.github.io/arthur-drive-web/#…` URL is tapped on a phone, Android checks here that the Arthur Drive app (`io.github.arthur_drive.arthur_drive_app`) belongs to this domain before opening the app directly. The web page itself is in [arthur-drive-web](https://github.com/arthur-drive/arthur-drive-web).

- `sha256_cert_fingerprints` is the SHA-256 of the app's release signing key (the line printed by `keytool -list -v`). Update it if the key changes.
- Jekyll skips dot-folders by default, so `_config.yml` says `include: [.well-known]`.
- Setup: the repo's Settings → Pages, Source "Deploy from a branch", `main`, `/ (root)`. It works once `https://arthur-drive.github.io/.well-known/assetlinks.json` shows the file.
