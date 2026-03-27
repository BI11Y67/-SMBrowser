# 🎬 SMBrowser — browser panel for Premiere Pro

**SMBrowser** is a full browser panel inside **Adobe Premiere Pro** (CEP). Keep reference sites, docs, and tools open next to your timeline—without juggling another app.

> **Folder name:** Install the extension as the folder **`BrowserPanel`** under CEP extensions (see below). **SMBrowser** is the product name shown in Premiere and in this panel.

---

## ✨ Features

- Multiple tabs, back / forward, reload
- Bookmark bar with add/remove
- Google search fallback for non-URL queries
- New Tab page with quick links
- Optional **update banner** when a newer release is published (see **Updates** below)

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

The panel can check for newer releases **at most once per 24 hours** (cached in `localStorage`). It compares your installed version from `CSXS/manifest.xml` (`ExtensionBundleVersion`) to a **`version.json`** file hosted on GitHub.

1. **Publish `version.json`** on your default branch (this repo includes a template at the root):

   ```json
   {
     "version": "1.2.0",
     "downloadUrl": "https://github.com/YOUR_USERNAME/YOUR_REPO/releases/latest"
   }
   ```

   Use [semver](https://semver.org/) (`major.minor.patch`). Set `downloadUrl` to your **GitHub Releases** page or a direct ZIP URL.

2. **Point the panel at your file:** in `index.html`, set `VERSION_CHECK_URL` to the raw GitHub URL, for example:

   `https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/version.json`

3. **Network access:** `CSXS/manifest.xml` includes a `<Network><DomainList>` allowlist for `raw.githubusercontent.com` and `github.com`. If you host `version.json` elsewhere, add that origin under `<DomainList>`.

4. **Offline / errors:** Failed checks fail silently (no error UI).

5. **Dismiss:** The banner can be dismissed for that version; a newer `version` in `version.json` will show again.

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

- Some sites (Google, YouTube, etc.) **block embedding in iframes** (`X-Frame-Options` / CSP)—that is a normal web security rule, not a bug in SMBrowser. Use the search bar / direct URLs as needed.
- Best for docs, Wikipedia, PM tools, and other sites that allow framing.
