# PurePlay — Minimal YouTube Web Player

PurePlay is a clean and distraction-free YouTube player that works directly in the browser. Paste any YouTube link (watch, shorts, youtu.be, embed, or just the video ID) and it plays instantly with a minimal UI.

## Features
- Plays any YouTube link or Shorts URL  
- Paste → Press Enter → Video opens  
- Clean UI with fullscreen & PiP (browser dependent)  
- Android PWA: Add to Home Screen + Share → PurePlay  
- iOS: Add to Home Screen support  
- Bookmarklet for 1-click “Open in PurePlay”  
- Fast load + offline shell via Service Worker

## Folder Structure
```
pureplay/
├── index.html
├── manifest.json
├── sw.js
├── icon-192.png
└── icon-512.png 

```

## Install as App
**Android (Chrome):** Menu → Add to Home Screen → then Share → PurePlay  
**iOS (Safari):** Share → Add to Home Screen

## Bookmarklet
Click **Bookmarklet** inside PurePlay, copy the generated URL, and save it as a browser bookmark.  
Use it on any YouTube page to open instantly in PurePlay.

## Supported Formats
- https://youtube.com/watch?v=ID  
- https://youtu.be/ID  
- https://youtube.com/shorts/ID  
- https://youtube.com/embed/ID  
- Raw video ID (11 characters)

---

## License
PurePlay is released under the **MIT License**.  
You are free to use, modify, distribute, and build upon this project for personal or commercial use.  
Attribution is appreciated but not required.