# Zulfi — Portfolio

Personal portfolio website for **Achmad Zulfi Fahmi** (D4 Teknik Multimedia dan Jaringan, Politeknik Negeri Jakarta), built as a lightweight static HTML/CSS/JS site with a flat pastel sticker aesthetic (**Slush** theme) and automatic light/dark mode.

**Live:** [fhaive.online](https://fhaive.online)

## Features

- **Slush pastel theme** — flat solid color bands, crisp `1px` outlines, pill navigation, scrolling marquee, subtle CSS floating ribbons/stickers, zero gradients, and zero box shadows.
- **Light & dark mode** — follows the browser's `prefers-color-scheme` by default with a persistent navbar toggle.
- **Homelab topology** — inline SVG diagram showing campus host, home LAN switch, and encrypted Tailscale mesh routing.
- **Projects** — Homelab Server Environment, **Switch — File Converter** ([convert.fhaive.online](https://convert.fhaive.online)), and [9rkeys-gateway (MAG)](https://github.com/Fhaivee/9rkeys-gateway) ([router.fhaive.online](https://router.fhaive.online)).
- **Experience & credentials** — organizational/research timeline plus linked certificates (LPPI DIGDAYA, IC2IE 2026, Duta GenRe Kota Depok 2025, Hi Campus 2026, Cisco NetAcad CCNA ITN & SRWE).
- **Zero runtime dependencies** — plain `index.html`, `css/style.css`, and `js/main.js`.

## Structure

```text
.
├── index.html          # Main page & inline SVG topology
├── css/style.css       # Slush light/dark theme & animations
├── js/main.js          # Theme toggle, nav tracking, mobile menu
├── assets/             # Profile photo & PDF certificates
├── Dockerfile          # nginx:alpine static build
└── docker-compose.yml  # Local container on port 3000
```

## Run Locally

```bash
# With Docker (http://localhost:3000)
docker compose up -d --build

# Or serve static files
npx serve . -l 3000
```

## Deployment

- **Production:** Deployed automatically from `main` via **Cloudflare Worker Builds** to [fhaive.online](https://fhaive.online).
- **Local / Self-hosted:** Rebuild with `docker compose up -d --build` after pulling changes.
