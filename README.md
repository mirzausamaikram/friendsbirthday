# Loveey Birthday Surprise (One-Page, Interactive)

A fully self-contained, mobile-friendly birthday experience for Loveey (Hello Kitty x Spiderman couple vibe) with countdown, confetti, photo flip cards, a gift spinner + reveal, subtle background balloons/sparkles, and a heartfelt letter.

## Run Locally
- Double-click `index.html` to open in your browser, or run a quick local server:

```bash
python -m http.server 5500
# open http://localhost:5500
```

## Host Fast (shareable link)
- **Live (GitHub Pages):** https://mirzausamaikram.github.io/friendsbirthday/
- **Netlify Drop:** https://app.netlify.com/drop → drag the folder → get a URL → share.
- **Vercel:** New project (Static/Other) → deploy → share the URL.
- **CodePen:** New Pen → paste the full `index.html` (HTML panel) → Share.

## Add/Replace Photos
- Upload your photos to Imgur (or any image host) and update the image paths in `index.html` (photo flip cards section).
- For gallery-style additions, include `<img src="YOUR_LINK" alt="Loveey" />` where desired.

## Customize Text
- Edit texts directly in `index.html` (titles, tiny wish, flip-card backs, letter body).

## Features Checklist
- Multi-step panels with “Continue” buttons.
- Countdown pill with progress bar; confetti bursts.
- Photo flip cards with rotating compliments; shuffle flip.
- Gift spinner with eased rotation and gift reveal.
- Love letter in envelope with smooth open + scroll.
- Subtle background balloons + twinkle sparkles.
- Mobile-first layout, inline CSS/JS for easy hosting.
