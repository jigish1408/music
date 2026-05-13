[README.md](https://github.com/user-attachments/files/27683542/README.md)
# 🎵 YT Music Web App

A YouTube Music-inspired music player web app. Deploy it instantly on GitHub Pages.

## Features

- 🎵 **Real playback** via YouTube IFrame API
- 🔍 **Live search** — filter tracks as you type
- 🔀 **Shuffle & Repeat** controls
- ❤️ **Like** songs
- 🎨 **Dark UI** with smooth animations
- ⌨️ **Keyboard shortcuts** — `Space` play/pause, `←` / `→` skip
- 📱 **Responsive layout**

## Deploy to GitHub Pages

1. Fork or clone this repo
2. Go to **Settings → Pages**
3. Set source: `main` branch → `/root` (or `/docs` folder)
4. Save — your app is live at `https://<username>.github.io/<repo>/`

## Run locally

Just open `index.html` in your browser — no build step needed.

## Tech Stack

- Vanilla HTML, CSS, JavaScript
- YouTube IFrame API (for real music playback)
- Google Fonts (Outfit + Space Mono)

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `Space` | Play / Pause |
| `→` | Next track |
| `←` | Previous track |

## Customizing Tracks

Edit the `TRACKS` array in `index.html`:

```js
const TRACKS = [
  { id: 0, title: "Song Name", artist: "Artist", emoji: "🎵", ytId: "YOUTUBE_VIDEO_ID", dur: "3:30" },
  // add more...
];
```

Get the `ytId` from any YouTube URL: `youtube.com/watch?v=THIS_PART`

---

Made with ❤️ — deploy, customize, enjoy.
