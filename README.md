# YouTube Clone — by UM4R F4ROOQ

![YouTube Clone home feed](assets/portfolio-cover.jpg)

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-red?style=flat-square)](https://youtube-clone-nine-swart.vercel.app) [![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML) [![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS) [![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)

> Day 01 / 2027 build-in-public project — built, published and posted in one day.

A faithful, fully working YouTube clone experience built with plain **HTML, CSS and JavaScript** — no frameworks, no build step.

**Live demo:** https://youtube-clone-nine-swart.vercel.app

## Features

- **Home feed** with collapsible sidebar, category chips that filter (Music, Urdu & Pakistani, Coding, Science, Film, Gaming, Entertainment, Nature, Live) and a Shorts shelf
- **Watch page** with official YouTube embed playback, like/dislike, subscribe, share (copy link + WhatsApp/X/Facebook), save to Watch Later or playlists, theater mode, miniplayer, description and working comments
- **Shorts player** — vertical snap-scrolling feed with like, dislike, comments, share and save
- **Channel pages** and a **Subscriptions feed** built from the channels you subscribe to
- **Search** with live suggestions, search history and voice search (where the browser supports it)
- **Notifications panel** derived from your subscriptions
- **Playlists, Watch Later, Liked videos and History** — all persisted in `localStorage`
- **Create** — add any YouTube video or Short by pasting its link (validated through YouTube's oEmbed endpoint, with plain error messages)
- **Dark / light appearance** toggle
- **Mobile layout** with bottom navigation and no horizontal overflow
- A catalog of 100+ real, playable videos and Shorts; every video ID was verified against YouTube's oEmbed endpoint before inclusion, and no view counts, durations or subscriber numbers are fabricated


## Tech

- HTML5, CSS3 (custom properties, grid, scroll-snap) and vanilla JavaScript in a single `index.html`
- Thumbnails from `i.ytimg.com`, playback through the official `youtube.com/embed` player
- State (subscriptions, likes, comments, playlists, history, theme) stored in the browser's `localStorage`

## Run locally

No dependencies and no build step. Either open `index.html` directly in a browser, or serve the folder:

```bash
# Python
python3 -m http.server 8000

# or Node
npx serve .
```

Then visit `http://localhost:8000`.

## Credit

Designed & built by **UM4R F4ROOQ** — web developer from Peshawar, Pakistan.
Portfolio: https://umarfarooq-one.vercel.app/

> **Disclaimer:** This is an unofficial clone built for learning and portfolio purposes. It is not affiliated with, endorsed by, or connected to YouTube or Google. All videos belong to their respective creators and play through YouTube's official embed player.
