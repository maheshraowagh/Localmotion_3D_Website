# Local Motion — 3D Scroll-Driven Website

A lightweight, zero-dependency **3D scroll-animation website** built for the **Local Motion Peach Vodka Soda** showcase. Instead of shipping heavy WebGL bundles, it pairs a **210-frame high-DPI HTML5 Canvas animation engine** with a minimal **Node.js HTTP server** configured for both local hosting and **Vercel serverless** deployment.

**Live Demo:** https://localmotion-3-d-website.vercel.app

---

## Features

- **Smooth Scroll-Driven 3D Sequence:** Renders `210` sequential image frames (`frames/ezgif-frame-*.jpg`) on a full-screen HTML5 `<canvas>` with linear interpolation (`LERP_FACTOR = 0.15`) for fluid scrubbing.
- **High-DPI & Responsive Cover Scaling:** Scales to `window.devicePixelRatio` and fills any viewport edge-to-edge on desktop and mobile.
- **Zero npm Dependencies:** Runs directly on Node.js built-ins (`http`, `fs`, `path`) with no runtime packages to install.
- **Production-Ready Asset Serving:** Explicit MIME types, `immutable` cache headers for images/fonts, proper `404` responses for missing assets (never returning HTML), and `index.html` fallback for page routes.
- **Vercel Serverless Ready:** `vercel.json` bundles `frames/**` and `public/**` into the `server.js` serverless function.
- **Kinetic UI & Editorial Design System:** Responsive mobile menu, scroll-linked hero overlay dissolve, Tailwind CSS custom theme, Google Fonts (`Syne`, `DM Sans`, `Plus Jakarta Sans`, `Playfair Display`), and documented design tokens in [`design-system.md`](design-system.md) (*Peach Craft Editorial*).

---

## Project Structure

```text
Localmotion_3D_Website/
├── index.html          # Main page layout, Tailwind config, inline styles & animation bootstrap
├── client.js           # Scroll-linked 210-frame canvas engine & mobile navigation logic
├── styles.css          # Additional responsive styling rules
├── server.js           # Zero-dependency Node.js HTTP server & Vercel serverless handler
├── design-system.md    # Peach Craft Editorial design tokens (colors, typography, components)
├── stitch-design.html  # Stitch design reference layout
├── vercel.json         # Vercel v2 config with frame/public asset tracing
├── package.json        # Start script (`node server.js`) and MIT license metadata
├── frames/             # 210 sequential animation frames (`ezgif-frame-*.jpg`)
├── public/             # Public static mirror (`index.html`, `client.js`, `styles.css`, `frames/`)
└── scripts/            # Utility server script (`server.js`)
```

---

## Quick Start

### Prerequisites
- **Node.js** (v18+ recommended)

### Run Locally
```bash
git clone https://github.com/maheshraowagh/Localmotion_3D_Website.git
cd Localmotion_3D_Website
npm start
```

Open `http://localhost:3000` (or set a custom port with `PORT=8080 npm start`).

---

## Configuration

The scroll animation can be customized inside `client.js`:

| Constant | Default | Description |
| :--- | :--- | :--- |
| `TOTAL_FRAMES` | `210` | Number of frames in the scroll sequence |
| `FRAME_PREFIX` | `'frames/ezgif-frame-'` | Path and filename prefix for frames |
| `FRAME_EXT` | `'.jpg'` | Image file extension |
| `LERP_FACTOR` | `0.15` | Smoothing factor for scroll-to-frame interpolation |

---

## Deployment (Vercel)

This repository includes a `vercel.json` that traces the `frames/**` and `public/**` directories into `server.js`:

```json
{
  "version": 2,
  "functions": {
    "server.js": {
      "includeFiles": "{frames/**,public/**}"
    }
  }
}
```

Import the repository in Vercel and deploy—no custom build command or environment variables are required.

---

## Roadmap

- Extract the scroll-driven canvas engine into a reusable, configurable module with TypeScript types
- Add lazy/progressive frame preloading and memory management for mobile devices
- Add `prefers-reduced-motion` accessibility support
- Add automated tests for `server.js` MIME handling, caching headers, and path normalization

---

## Contributing

Contributions, issues, and feature requests are welcome. Feel free to open an issue or submit a pull request.

## License

This project is licensed under the [MIT License](LICENSE).
