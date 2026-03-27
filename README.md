# 🎬 Browser Panel — Premiere Pro CEP Extension

A full browser panel inside Adobe Premiere Pro. No more switching to Chrome!

---

## Features
- Multiple tabs
- Back / Forward navigation
- Bookmark bar (with add/remove)
- Google search fallback for non-URL queries
- New Tab page with quick links
- Stays alive inside Premiere — no switching apps

---

## Installation

### Step 1 — Enable unsigned extensions in Premiere
Open **Terminal** (Mac) or **PowerShell** (Windows) and run:

**Mac:**
```bash
defaults write com.adobe.CSXS.11 PlayerDebugMode 1
```
**Windows (run as Admin):**
```powershell
reg add HKCU\Software\Adobe\CSXS.11 /v PlayerDebugMode /t REG_SZ /d 1 /f
```
> Change `CSXS.11` to match your Premiere version (CSXS.9 = CC2019, CSXS.10 = CC2020, CSXS.11 = CC2021+)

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

Copy the entire `BrowserPanel` folder there.

---

### Step 3 — Open in Premiere Pro

1. Launch (or restart) Adobe Premiere Pro
2. Go to **Window → Extensions → Browser Panel**
3. Done 🎉

---

## Folder Structure
```
BrowserPanel/
├── index.html       ← The browser UI
├── CSXS/
│   └── manifest.xml ← Extension config
└── .debug           ← Dev debug config
```

---

## Notes
- Some sites (e.g. Google, YouTube) block embedding in iframes — this is a browser security restriction (X-Frame-Options), not a bug in the extension. Use the Google search fallback to navigate to most content.
- Works best for reference sites, Wikipedia, documentation, YouTube (via direct URL), project management tools, etc.
