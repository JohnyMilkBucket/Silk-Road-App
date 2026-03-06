# ⚖ Silk Road Tracker — Desktop App

## How to build the .exe (2 commands)

### Requirements
- [Node.js](https://nodejs.org) — download and install the LTS version (free, takes 2 min)

### Steps

1. Open a terminal / Command Prompt in this folder  
   *(Right-click the folder → "Open in Terminal" or "Open PowerShell window here")*

2. Run these two commands:

```
npm install
npm run build
```

That's it! When it finishes, look in the **`dist/`** folder.  
You'll find **`Silk Road Tracker Setup 1.0.0.exe`** — double-click to install.

---

After installing, **Silk Road Tracker** will appear in your Start Menu and on your Desktop.

## Notes
- Your trade data is saved in memory while the app is open (same as the HTML version)
- Works on Windows 10 and Windows 11 (64-bit)
- The build step downloads Electron (~80MB) once — after that it's instant
