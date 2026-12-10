<div align="center">

# Eyad Flex

**A sleek, glassmorphic cinema discovery and streaming web app powered by TMDB and VidSrc.**

[![HTML5](https://img.shields.io/badge/HTML5-Single%20File-E34F26?style=for-the-badge&logo=html5&logoColor=white)](index.html)
[![TMDB API](https://img.shields.io/badge/Data-TMDB%20API-01B4E4?style=for-the-badge&logo=themoviedatabase&logoColor=white)](https://www.themoviedb.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

![Eyad Flex home screen](docs/screenshots/home-desktop.png)

</div>

---

## Screenshots

| Top 10 & trending rows | Title details |
| :---: | :---: |
| ![Top 10 and trending rows](docs/screenshots/rows-desktop.png) | ![Title detail modal](docs/screenshots/detail-desktop.png) |

| Instant search | Mobile |
| :---: | :---: |
| ![Instant search](docs/screenshots/search-desktop.png) | ![Mobile home](docs/screenshots/home-mobile.png) |

<p align="center">
  <img src="docs/screenshots/rows-mobile.png" alt="Browsing rows on mobile" width="320" />
</p>

---

## Features

- **Glassform UI** — Frosted glass header, floating navigation pill, translucent media cards, specular highlights, and ambient background gradients.
- **Live TMDB Catalog** — Real-time trending hero slider, Top 10 rankings, and curated rows for movies, series, action, comedy, drama, and new releases with a 10-minute in-memory cache.
- **Browse by Provider** — 16 custom vector streaming service icons (Netflix, Prime Video, Disney+, Apple TV+, Hulu, HBO Max, Paramount+, Peacock, Crunchyroll, and more) that filter movies by provider.
- **Title Details** — Rich detail modal with artwork, rating, genres, overview, YouTube trailer, and season/episode pickers for TV series.
- **Integrated Playback** — Built-in VidSrc.to theater player modal with quick episode switching for TV series.
- **Instant Multi-Search** — Debounced live search across movies and TV shows with keyboard navigation (`Esc` to close modals).
- **My List** — Persistent watchlist saved locally in `localStorage`.
- **Fully Responsive** — Adaptive layout for desktop and mobile, in a single self-contained file.

---

## Tech Stack

| Layer | Tools |
| --- | --- |
| App | Single-file HTML5 + CSS + vanilla JavaScript |
| Catalog data | [TMDB API](https://www.themoviedb.org/) (trending, search, details, providers) |
| Playback | VidSrc.to embed player, YouTube trailers |
| State | `localStorage` watchlist, in-memory response cache |

---

## Quick Start

1. Clone or download this repository:
   ```bash
   git clone https://github.com/eyad09268/Eyad_cima.git
   cd Eyad_cima
   ```
2. Open `index.html` directly in any modern browser, or serve it locally:
   ```bash
   python3 -m http.server 8080
   ```
3. Visit `http://localhost:8080`.

---

## Deploy with GitHub Pages

1. Go to your repository **Settings → Pages**.
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select `main` and `/ (root)`, then click **Save**.
4. Your site will be live at `https://eyad09268.github.io/Eyad_cima/`.

---

## Project Structure

```text
Eyad_cima/
├── index.html          # Self-contained single-file web application
├── docs/screenshots/   # README screenshots
├── README.md           # Project documentation
└── LICENSE             # MIT License
```

---

## Disclaimer

Eyad Flex does not host any video files on its servers. All streams are provided by non-affiliated third parties, and catalog metadata/artwork are powered by [TMDB](https://www.themoviedb.org/).
