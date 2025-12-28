# Loveey Birthday Surprise (One-Page, Interactive)

A fully self-contained, mobile-friendly birthday experience for Loveey (Hello Kitty x Spiderman couple vibe) with music, confetti, falling hearts, playlist, wish-making, virtual cake cut, flip cards, and a heartfelt letter.

## Run Locally
- Double-click `index.html` to open in your browser, or run a quick local server:

```bash
python -m http.server 5500
# open http://localhost:5500
```

## Host Fast (shareable link + WhatsApp/QR)
- **Netlify Drop (fastest):** https://app.netlify.com/drop → drag the folder → get a URL → share.
- **GitHub Pages:** new repo → upload files → Settings → Pages → Branch `main` / Root → use the live URL.
- **Vercel:** New project (Static/Other) → deploy → share the URL.
- **CodePen:** New Pen → paste the full `index.html` (HTML panel) → Share.

## Add/Replace Photos
- Upload your photos to Imgur (or any image host) and replace the `cover` URLs in the playlist array or add new images where you like in `index.html`.
- For gallery-style sections, add `<img src="YOUR_LINK" alt="Loveey" />` where desired.

## Customize Text & Music
- Edit texts directly in `index.html` in each section (playlist titles, wish messages, flip-card backs, letter body).
- Replace audio URLs in the playlist array and background music snippet with your preferred tracks.

## Features Checklist
- Multi-step panels with “Continue” buttons.
- Confetti, falling hearts, shooting stars, pastel pink/beige background.
- Playlist with 4 tracks (fake/preview audio ready), wish screen, virtual cake cutting (touch draw), flip cards, love letter, finale.
- Mobile-first layout, inline CSS/JS for easy hosting.
