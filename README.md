# NFS Photography Portfolio

[![CI & Build](https://github.com/nfsprogramming/NFS-Photography/actions/workflows/ci.yml/badge.svg)](https://github.com/nfsprogramming/NFS-Photography/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-red.svg)](LICENSE)

Interactive portfolio web application for **NFS Photography** (ESTD 2024) by mobile photographer **Nifras**, built with React 19, Vite 7, Tailwind CSS v4, Framer Motion, GSAP, and Three.js.

Live site: [nfsphotography.vercel.app](https://nfsphotography.vercel.app)

---

## Features

- **3D Starfield Hero**: Interactive Three.js particle canvas (`@react-three/fiber`, `@react-three/drei`) with typewriter intro text.
- **Filterable Portfolio Gallery**: Masonry grid with category filters (`All`, `Minimalist`, `Lifestyle`, `Street`, `Urban`, `Nature`, `Macro`), skeleton loading states, and EXIF metadata (`ISO`, focal length, aperture, shutter speed, device).
- **Interactive Lightbox & Certificate Modal**: Full-resolution photo viewer with keyboard navigation (`Escape`, `ArrowLeft`, `ArrowRight`) and official recognition certificate inspection.
- **About, Stats & Process**: Scroll-triggered word reveal (`GSAP`), animated milestone counters, and 4-step creative workflow.
- **Contact Form & Social Links**: Client-side validated inquiry form powered by EmailJS (`@emailjs/browser`) with honeypot spam filtering, 30-second submission cooldown, and direct Instagram / WhatsApp / email links.
- **Motion & UX**: Lenis smooth scrolling, Framer Motion transitions, and custom cursor follower.
- **Security Hardening**: Strict Content-Security-Policy and security headers configured in both [vercel.json](vercel.json) and [nginx.conf](nginx.conf).

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React 19, React DOM 19 |
| **Build Tool** | Vite 7 (`@vitejs/plugin-react`) |
| **Styling** | Tailwind CSS v4 (`@tailwindcss/vite`), PostCSS, Autoprefixer |
| **Animation & Scroll** | Framer Motion, GSAP (`ScrollTrigger`), Lenis |
| **3D Graphics** | Three.js, React Three Fiber, React Three Drei |
| **Icons & Messaging** | Lucide React, EmailJS (`@emailjs/browser`) |
| **Linting & CI** | ESLint 9, GitHub Actions |
| **Deployment** | Vercel (`vercel.json`), Docker + Unprivileged Nginx (`Dockerfile`, `docker-compose.yml`) |

---

## Prerequisites

- **Node.js** 20+ (CI uses Node 20) and **npm** 9+
- **OR Docker** (with Docker Compose v2) for containerized builds with no local Node.js installation

---

## Installation & Usage

1. Clone the repository:
   ```bash
   git clone https://github.com/nfsprogramming/NFS-Photography.git
   cd NFS-Photography
   ```

2. Install dependencies:
   ```bash
   npm ci
   ```

3. Configure environment variables:
   ```bash
   cp .env.example .env
   ```
   Fill in `VITE_EMAILJS_SERVICE_ID`, `VITE_EMAILJS_TEMPLATE_ID`, and `VITE_EMAILJS_PUBLIC_KEY` in `.env`.

4. Start the development server (`http://localhost:5173`):
   ```bash
   npm run dev
   ```

---

## Docker

Run the production build in an unprivileged Nginx container (`nginxinc/nginx-unprivileged:1.27-alpine`, read-only root filesystem, non-root UID 101) with no local Node.js install required:

```bash
cp .env.example .env
docker compose up --build -d
```

Open `http://localhost:8080`.

```bash
docker compose logs -f          # View logs
docker compose down             # Stop container
docker compose down -v --rmi local  # Remove container and local image
```

---

## Scripts, Testing & Build

```bash
npm audit --audit-level=high   # Dependency vulnerability check
npm run lint                   # ESLint across src/
npm run build                  # Production bundle -> dist/
npm run preview                # Preview dist/ locally
```

---

## Project Structure

```text
NFS-Photography/
├── .github/workflows/ci.yml   # CI workflow (audit, lint, build)
├── public/                    # Static images, portrait, certificate, favicon
├── src/
│   ├── components/            # UI sections (Hero, About, Stats, Gallery, Process, Recognition, Contact, Footer, Navbar)
│   ├── data/                  # gallery.js (photos & EXIF), certificates.js
│   ├── App.jsx                # Root layout & lazy-loaded sections
│   ├── index.css              # Tailwind v4 & design tokens
│   └── main.jsx               # React entry point
├── .dockerignore
├── .env.example               # EmailJS environment variable template
├── Dockerfile                 # Multi-stage Node 20 -> unprivileged Nginx build
├── docker-compose.yml         # Hardened local production container
├── nginx.conf                 # Nginx SPA routing & security headers
├── vercel.json                # Vercel SPA rewrites & security headers
├── vite.config.js             # Vite & manual chunk configuration
├── eslint.config.js           # ESLint 9 flat config
├── package.json
└── LICENSE
```

---

## Releases

Pre-built production web bundles (`dist.zip`) and SHA-256 checksums are published on [GitHub Releases](https://github.com/nfsprogramming/NFS-Photography/releases).

---

## Limitations

- EmailJS is a client-side service; `VITE_EMAILJS_*` values are bundled into the frontend at build time. Configure Allowed Origins and rate limits in your EmailJS dashboard.
- No automated unit/E2E test suite is currently configured (`npm run lint` and `npm run build` are the automated checks).

---

## Contributing

Issues and pull requests are welcome. Please run `npm run lint` and `npm run build` before opening a PR.

---

## License

This project is licensed under the [MIT License](LICENSE) &copy; 2026 NFS Programming.
