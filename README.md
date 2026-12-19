<p align="center">
  <img src=".github/assets/banner.svg" alt="ClipBoard Pro — A premium macOS clipboard manager — history, pins, emoji and GIF picker, snippets, a global shortcut and auto-paste into any app." width="100%">
</p>

<h1 align="center">ClipBoard Pro</h1>

<p align="center">
  <b>A premium macOS clipboard manager — history, pins, emoji and GIF picker, snippets, a global shortcut and auto-paste into any app.</b>
</p>

<p align="center">
  <a href="https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac/releases/latest"><img src="https://img.shields.io/github/v/release/Mostafijemon24/ClipBoard-Pro-For-Mac?color=F59E0B" alt="Latest release"></a>
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000?logo=apple" alt="macOS Apple Silicon">
  <img src="https://img.shields.io/badge/Electron-35-47848F?logo=electron&logoColor=white" alt="Electron">
  <img src="https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black" alt="React 19">
  <img src="https://img.shields.io/badge/TypeScript-5.8-3178C6?logo=typescript&logoColor=white" alt="TypeScript">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT licence"></a>
</p>

<p align="center">
  <a href="#download-macos-apple-silicon">Download</a> ·
  <a href="#বাংলায়-দ্রুত-শুরু">বাংলা</a> ·
  <a href="#build-from-source">Build from source</a> ·
  <a href="#changelog">Changelog</a>
</p>

---

## বাংলায় দ্রুত শুরু

1. **[Releases](https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac/releases/latest)** থেকে `ClipBoard.Pro-1.2.5-arm64.dmg` ডাউনলোড করুন।
2. DMG খুলে **Applications** ফোল্ডারে অ্যাপ টেনে রাখুন।
3. প্রথমবার খুলতে **Terminal** খুলে এই কমান্ড চালান:
   ```bash
   bash "/Applications/ClipBoard Pro.app/Contents/Resources/fix-gatekeeper.sh"
   ```
   অথবা ম্যানুয়ালি:
   ```bash
   xattr -cr "/Applications/ClipBoard Pro.app"
   codesign --force --deep --sign - --timestamp=none "/Applications/ClipBoard Pro.app"
   open "/Applications/ClipBoard Pro.app"
   ```
4. যদি এখনও **Unverified** দেখায় — **System Settings → Privacy & Security** → নিচে scroll → **Open Anyway** চাপুন।
5. **System Settings → Privacy & Security → Accessibility**-তে `ClipBoard Pro` allow করুন।
6. যেকোনো জায়গায় **`⌃⌘V`** (Control + Command + V) চাপুন — cursor-এ popup খুলবে।
7. কোনো item ক্লিক করলে সেটা স্বয়ংক্রিয়ভাবে editor-এ paste হবে।

> এটি **menu bar app** — Dock-এ আইকন দেখা নাও যেতে পারে। Menu bar-এর clipboard icon বা shortcut ব্যবহার করুন।

---

## Download (macOS Apple Silicon)

| File | Description |
|------|-------------|
| [**DMG Installer**](https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac/releases/download/v1.2.5/ClipBoard.Pro-1.2.5-arm64.dmg) | Recommended — drag to Applications |
| [**ZIP Archive**](https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac/releases/download/v1.2.5/ClipBoard.Pro-1.2.5-arm64-mac.zip) | Portable `.app` bundle |

> Requires **macOS 12+** on **Apple Silicon (M1/M2/M3)**. Intel Mac support may be added in a future release.

---

## Features

### Clipboard
- **Live clipboard capture** — text, images, and file names auto-saved
- **Image thumbnails** — copied images show as small previews
- **Pin items** — pinned clips stay until you unpin them
- **Archive & delete** — three-dot menu on each item
- **Clear all** — remove unpinned history in one click

### Clipboard History Modes
| Mode | Behavior |
|------|----------|
| **History ON** | Unpinned items kept **24 hours**; pinned items kept **forever** |
| **History OFF** | Unpinned items kept **1 hour** (session); auto-deleted after |

### Popup & Shortcut
- **Default shortcut:** `⌃⌘V` (Control + Command + V)
- Popup opens **at your mouse cursor**
- Click any item → **auto-paste** into the last active text field
- Shortcut is **customizable** in Settings and saved permanently

### Content Pickers
- **Emoji** — full emoji library with search & categories
- **GIFs** — Tenor-powered search & trending (fast static previews)
- **Special Characters** — currency, math, arrows, Greek, shapes, etc.
- **Text Snippets** — notepad-style notes saved in local storage

### macOS Integration
- **Menu bar tray icon** — click to open popup
- **Background clipboard monitoring** — works even when popup is closed
- **No Dock icon** — stays out of the way (LSUIElement)

---

## Screenshots & Usage

```
1. Copy anything on your Mac (text, image, code)
2. Press ⌃⌘V anywhere
3. Popup appears above your cursor
4. Click an item → it pastes into your editor automatically
```

### Changing the Shortcut
1. Open popup → **Settings** tab
2. Scroll to **Popup Shortcut**
3. Click the shortcut box → press your new key combination
4. Click **Save Shortcut**

---

## Build from Source

### Requirements
- macOS 12+
- [Node.js](https://nodejs.org/) 20+
- npm 9+

### Install dependencies

```bash
git clone https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac.git
cd ClipBoard-Pro-For-Mac
npm install
```

> If `npm install` times out, run:
> ```bash
> npm config set fetch-timeout 300000
> npm config set fetch-retries 5
> node scripts/fix-electron.js
> ```

### Development (hot reload)

```bash
npm run electron:dev
```

This starts Vite + Electron. Use `⌃⌘V` to test the popup.

### Production build

```bash
npm run electron:build
```

**Output:**
```
release/ClipBoard Pro-1.2.5-arm64.dmg
release/ClipBoard Pro-1.2.5-arm64-mac.zip
release/mac-arm64/ClipBoard Pro.app
```

### Web-only dev (browser)

```bash
npm run dev
# → http://localhost:5173
```

---

## Project Structure

```
ClipBoard Pro/
├── assets/icons/         # Legacy app icon (AppIcon.appiconset)
├── electron/
│   ├── main.cjs          # Electron main process (tray, shortcut, clipboard)
│   └── preload.cjs       # Secure IPC bridge
├── src/
│   ├── App.tsx           # Main UI & clipboard logic
│   ├── components/       # EmojiPicker, GifPicker, SpecialCharPicker, etc.
│   └── lib/              # Utilities
├── scripts/
│   ├── electron-dev.sh   # Dev launcher
│   ├── fix-electron.js   # Fixes incomplete Electron binary installs
│   └── create-icons.js   # App & tray icons
├── build/
│   └── entitlements.mac.plist
└── package.json
```

---

## Permissions

| Permission | Why |
|------------|-----|
| **Accessibility** | Required to simulate `⌘V` paste into other apps |
| **Clipboard** | Read copied text and images for history |

Grant in: **System Settings → Privacy & Security → Accessibility**

---

## Troubleshooting

### App won't open / shows "Unverified" (Gatekeeper)

macOS blocks unsigned downloaded apps. Fix in Terminal:

```bash
bash scripts/fix-gatekeeper.sh "/Applications/ClipBoard Pro.app"
```

Or from the project:

```bash
npm run electron:open-fix
```

If it still won't open on **macOS Sequoia+**:
1. Double-click the app once (dismiss the error)
2. **System Settings → Privacy & Security** → scroll to **Security**
3. Click **Open Anyway** next to ClipBoard Pro

> Right-click → Open alone may not work on newer macOS versions.

### `Electron failed to install` / `Framework not loaded`
```bash
node scripts/fix-electron.js
npm run electron:dev
```

### `npm install` network timeout
```bash
npm config set fetch-timeout 300000
npm install --registry https://registry.npmmirror.com
node scripts/fix-electron.js
```

### Auto-paste not working
1. Check **Accessibility** permission is granted
2. Click into a text field first, then open popup and select an item
3. Restart the app after granting permission

### GIFs not loading (dev mode)
Vite proxy handles CORS in dev. In production Electron fetches Tenor API directly.

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| UI | React 19 + TypeScript |
| Styling | Tailwind CSS 4 |
| Desktop | Electron 35 |
| Build | Vite 6 + electron-builder |
| GIFs | Tenor API |
| Emojis | emoji-mart |

---

## Changelog

### v1.2.1 (2026-06-07)
- Improved macOS Gatekeeper fix — bundled `fix-gatekeeper.sh` inside the app
- Recursive ad-hoc signing for all Electron binaries before DMG packaging
- Updated install instructions for macOS Sequoia+ (Open Anyway flow)

### v1.2.0 (2026-06-06) — Final Release
- Complete macOS app with legacy icon and **ClipBoard Pro** branding
- Global shortcut `⌃⌘V`, cursor popup, auto-paste into any app
- Clipboard history (24h / 1h), pin, archive, delete
- Emoji, GIF, special characters, text snippets
- Customizable shortcut saved in Settings
- Menu bar tray + background clipboard monitoring

### v1.1.1 (2026-06-06)
- Renamed to **ClipBoard Pro**
- Restored **legacy app icon** from the original Swift version

### v1.1.0 (2026-06-06)
- Full **Electron + React** rewrite with modern UI
- Global shortcut `⌃⌘V` with cursor-position popup
- Auto-paste into any macOS app
- Clipboard history with 24h / 1h retention modes
- Pin / archive / delete management
- Emoji, GIF, special character, and snippet pickers
- Customizable & persistent keyboard shortcut
- Menu bar tray integration
- Background clipboard monitoring

### v1.0.0
- Initial Swift / native macOS version (legacy)

---

## License

MIT © [Mostafij Emon](https://github.com/Mostafijemon24)

---

## Links

- **Releases:** https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac/releases
- **Issues:** https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac/issues
- **Repository:** https://github.com/Mostafijemon24/ClipBoard-Pro-For-Mac

---

<div align="center">

### Author

**Md Mostafijur Rahman (Mostafij Emon)**<br>
Lead Website Designer &amp; full-stack developer · Dhaka, Bangladesh

[![Portfolio](https://img.shields.io/badge/Portfolio-mostafijemon.com-0D152C?style=flat-square)](https://mostafijemon.com)
[![GitHub](https://img.shields.io/badge/GitHub-Mostafijemon24-181717?style=flat-square&logo=github)](https://github.com/Mostafijemon24)
[![Email](https://img.shields.io/badge/Email-hello%40mostafijemon.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:hello@mostafijemon.com)

If this project is useful to you, please give it a ⭐. It helps other people find it.

</div>
