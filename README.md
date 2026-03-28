# 🎬 SMBrowser — browser panel for Premiere Pro

**SMBrowser** is a full browser panel inside **Adobe Premiere Pro** (CEP). Keep reference sites, docs, and tools open next to your timeline—without juggling another app.

> **Folder name:** Install the extension as the folder **`BrowserPanel`** under CEP extensions (see below). **SMBrowser** is the product name shown in Premiere and in this panel.

---

## ✨ Features

- Multiple tabs, back / forward, reload
- Bookmark bar with add/remove
- Google search fallback for non-URL queries
- New Tab page with quick links
- Optional **update dialog** when a newer release is published (see **Updates** below)
- **Open in system browser** for the current URL (helps with Google Sheets and sites that complain about an old embedded browser)

---

## 📦 Installation

### Step 1 — Enable unsigned extensions

Open **Terminal** (Mac) or **PowerShell** (Windows):

**Mac:**
```bash
defaults write com.adobe.CSXS.11 PlayerDebugMode 1
```

**Windows (run as Admin):**
```powershell
reg add HKCU\Software\Adobe\CSXS.11 /v PlayerDebugMode /t REG_SZ /d 1 /f
```

> Use the **CSXS** number that matches your Premiere build (e.g. `CSXS.9` ≈ CC 2019, `CSXS.10` ≈ CC 2020, `CSXS.11` ≈ CC 2021+).

---

### Step 2 — Copy the extension folder

**Mac:**
```
/Library/Application Support/Adobe/CEP/extensions/BrowserPanel/
```

**Windows:**
```
C:\Program Files (x86)\Common Files\Adobe\CEP\extensions\BrowserPanel\
```

Copy this entire project folder there and keep the folder name **`BrowserPanel`** (or rename consistently—your `CSXS` folder path must match where Premiere looks for extensions).

---

### Step 3 — Open in Premiere Pro

1. Launch or restart **Adobe Premiere Pro**
2. Go to **Window → Extensions → SMBrowser**
3. Done 🎉

---

## 🔄 Updates & `version.json`

The panel checks GitHub **at most once per 24 hours** (cached in `localStorage`). It compares **`ExtensionBundleVersion`** in `CSXS/manifest.xml` to the **`version`** field in **`version.json`**. If the remote version is **newer**, a **modal** appears with **Download update** (opens `downloadUrl`) and **Not now** (dismisses that version until you publish a higher version).

### Your workflow (publisher)

1. Bump **`ExtensionBundleVersion`** (and the inner `Extension` `Version`) in **`CSXS/manifest.xml`** in the ZIP you ship.
2. Commit and push the same release number (or higher) into root **`version.json`** on your default branch so **`version`** is greater than what users already installed.
3. Set **`downloadUrl`** to your **GitHub Releases** page or a direct **ZIP** link.
4. Ensure **`VERSION_CHECK_URL`** in `index.html` is the **raw** file URL, e.g.  
   `https://raw.githubusercontent.com/BI11Y67/-SMBrowser/main/version.json`  
   (not a `github.com/.../blob/...` page).

### User workflow

1. When the dialog appears, click **Download update** and get the new ZIP (or installer) from your release.
2. **Quit Premiere Pro.**
3. Replace the extension folder under Adobe **CEP** `extensions` (e.g. **BrowserPanel**) with the new contents.
4. **Restart Premiere** and open **Window → Extensions → SMBrowser** again.

Failed checks show no UI. If you host `version.json` elsewhere, add that host to `<DomainList>` in `manifest.xml`.

---

## 📁 Folder structure

```
BrowserPanel/
├── index.html          ← Panel UI + update check script
├── version.json        ← Template for GitHub-hosted release info
├── CSXS/
│   └── manifest.xml    ← Extension id, version, network allowlist
└── .debug              ← Dev / debug (CEP)
```

---

## 📝 Notes

- **Telegram (reporting):** A default bookmark **Report issue (Telegram)** points at `https://t.me/bi111y67` (change **`TELEGRAM_REPORT_URL`** at the top of the script in `index.html` if needed). Users can **remove** it like any other bookmark; no site opens on launch.
- **Embedded “update your browser”:** Premiere’s CEP browser is older than desktop Chrome. This build sets a **modern User-Agent** via `CEFCommandLine` in `manifest.xml` and adds **↗** (open current page in **system browser**) in the toolbar for sites like **Google Sheets** that still block or nag in the iframe.
- **Bookmarks / theme storage:** Data is saved to `localStorage` and mirrored to **`smbrowser-storage.json`** in the extension folder when CEP file APIs are available.
- Some sites still **block iframes** or break inside embedded browsers—that is a normal web security / compatibility limit, not specific to SMBrowser.
