# 💕 Our Love Website — Installation Guide for Windows 10

A fully animated romantic website built with HTML, CSS, and JavaScript.
No server required. Works offline.

---

## 📁 What's Inside

```
romantic-website/
├── index.html          ← Login page (open this first!)
├── home.html           ← Main romantic experience
├── README.md           ← This file
└── assets/
    ├── images/         ← (optional: add photos here)
    └── audio/
        └── music.mp3   ← (optional: add your romantic music here)
```

---

## 🔐 Login Credentials

| Field    | Value       |
|----------|-------------|
| Username | `anna`      |
| Password | `15may2009` |

---

## ⚡ Quick Start — Windows 10 (3 Options)

---

### OPTION 1 — Open Directly (Simplest)

1. Extract the ZIP file anywhere (e.g., Desktop)
2. Open the `romantic-website` folder
3. Double-click `index.html`
4. It opens in your browser!
5. Login with the credentials above

> ✅ Works in Chrome, Edge, Firefox

---

### OPTION 2 — Use VS Code Live Server (Best Experience)

1. Download **VS Code**: https://code.visualstudio.com/
2. Open VS Code
3. Go to **Extensions** (Ctrl+Shift+X)
4. Search for **"Live Server"** by Ritwick Dey
5. Click **Install**
6. Open the `romantic-website` folder in VS Code: `File → Open Folder`
7. Right-click on `index.html` → **"Open with Live Server"**
8. Your browser opens at `http://127.0.0.1:5500/index.html`

> ✅ Best for full audio support and smooth performance

---

### OPTION 3 — Python Local Server (If Python is installed)

1. Open Command Prompt (`Win + R` → type `cmd` → Enter)
2. Navigate to the folder:
   ```
   cd C:\Users\YourName\Desktop\romantic-website
   ```
3. Run:
   ```
   python -m http.server 8080
   ```
4. Open Chrome/Edge and go to: `http://localhost:8080`

---

## 🎵 Adding Background Music

1. Find a romantic MP3 song (Spotify, YouTube → MP3 converter, etc.)
2. Rename it to `music.mp3`
3. Place it in the `assets/audio/` folder
4. That's it! The website auto-detects it.

> 💡 Recommended: Instrumental romantic piano music works best.

---

## 🌐 Deploy to GitHub Pages (Share Online)

1. Create a free account at https://github.com
2. Create a **New Repository** (click the + button)
3. Name it: `love` or anything you want
4. Upload all files (drag and drop)
5. Go to **Settings → Pages**
6. Under "Source" → select `main` branch → click **Save**
7. Your site is live at:
   `https://yourusername.github.io/love/`

> 💕 Share this link with Anna!

---

## 📱 Viewing on Mobile

- Connect your phone to the same Wi-Fi as your PC
- Use Option 2 or 3 above on your PC
- On your phone browser, go to: `http://YOUR_PC_IP:8080`
  (Find your IP: search "What is my IP" in the browser or `ipconfig` in cmd)

---

## 🛠️ Troubleshooting

| Problem | Solution |
|---------|----------|
| Music doesn't play | Click anywhere on the page first (browser requires interaction) |
| Animations are slow | Use Chrome or Edge (not Internet Explorer) |
| Page looks broken | Make sure all files are in the same folder |
| Login fails | Username is `anna` (lowercase), password is `15may2009` |
| Fonts not loading | Make sure you have internet connection (fonts load from Google) |

---

## 💡 Customization Tips

- **Change the date**: In `home.html`, search for `2009-05-15` and change to your special date
- **Change her name**: Search for `Anna` and replace
- **Change colors**: Edit `:root` CSS variables in `home.html`
- **Edit the love letter**: Search for `letterText` in `home.html`

---

Made with 💖 — For Anna, always and forever.
"# music" 
