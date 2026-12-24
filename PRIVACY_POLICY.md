# 🔐 Privacy Policy — **AegisGallery**

Effective: November 2026

Current version of this policy: https://mattsfreedomapps.com/apps/aegisgallery/privacy

AegisGallery is an offline-first private photo vault. This policy describes what the app does with your data.

## 💿 Data Collection ✅

We collect nothing. AegisGallery has no accounts, no analytics, no advertising SDKs, and no network access for your media. Your photos, videos, passwords, and keys never leave your device through this app.

A few small settings are stored locally on your device only: your theme choice, lock options, a counter of failed share-code attempts, and a record that a share file was already opened (so it cannot be opened a second time in this app). This data has nowhere to go — the app never transmits it.

## 🔒 How Your Media Is Handled ✅

- Photos and videos you lock are encrypted on your device with AES-256-GCM before they are stored in the vault
- Your password is never stored. A key derived from it unlocks the vault only while the app holds it in memory. There is no password reset
- If you enable biometric unlock, the vault key is sealed in the Android Keystore and released only after your biometric authenticates. It cannot be extracted by the app. The vault lock is separate from the app lock
- The vault auto-locks on the timer you set and when the screen turns off, if you enable those options
- Secure wipe uses cryptographic erasure: destroying the key destroys the file
- If you choose a custom vault folder, encrypted vault files live in that folder so they survive an uninstall. They remain encrypted and unreadable without your password or recovery key
- If you create a share (`.apmf`), the file is encrypted before it leaves your device; its filename, type, and expiry are encrypted inside it. You send the file and the code yourself through your own channel — the app never transmits it. In AegisGallery the receiver can open it once, within the expiry you chose
- Screenshots can never capture the app's interface: vault content is always screenshot-blocked, and in the viewer a screenshot taken while any controls are visible comes out black. Media itself is screenshot-able only where you see it on screen

## 📍 Permissions and Why ✅

- **Photo/media access** — to display your on-device gallery and to lock or restore items you choose
- **All files access** — to read and restore files into the folders you pick, and to destroy a share file you open (deletion is restricted to your Downloads folder)
- **Biometric** — only if you enable biometric unlock, to authenticate you on this device

## 🌐 Network Access ✅

AegisGallery has no internet permission. It makes no network connections, and files leave the device only when you explicitly share them yourself.

## 💾 Backup and Restore

Backing up the vault folder plus your password or recovery key is your responsibility. Without the password or recovery key, locked items cannot be recovered by anyone, including the developer.

## Children

The app has no online features and collects no data from anyone, including children.

## 📝 Changes

If this policy changes, the updated copy ships with the app, and the current version is posted at https://mattsfreedomapps.com/apps/aegisgallery/privacy

## 📨 Contact

If you have questions about this privacy policy or encounter issues with the app, contact the developer at [privacy@mattsfreedomapps.com](mailto:privacy@mattsfreedomapps.com?subject=AegisGallery%20privacy%20policy%20question) or [support@mattsfreedomapps.com](mailto:support@mattsfreedomapps.com?subject=AegisGallery%20support).
