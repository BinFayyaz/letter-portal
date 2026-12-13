> **Credits:** **Fahham Bin Fayyaz**, developer at **BinFayyaz Devs**

# Letter Portal 2

A scroll-driven SVG typographic zoom transition built with HTML, CSS, and vanilla JavaScript. A giant extruded yellow word **PORTAL** sits over a bold backdrop, and scrolling zooms the camera straight through the cutout hole of the letter `O` until it fills the viewport and reveals the content beneath.

## Features

- **SVG Cutout Portal**: Uses an SVG `evenodd` path mask and stacked depth layers to create a sharp, scalable 3D-extruded `PORTAL` centerpiece.
- **Exponential Scroll Zoom**: Logarithmic scaling smoothly accelerates the camera into the center of the `O` along a `600vh` scroll runway.
- **Seamless Page Reveal**: Fades in the underlying content section once the cutout expands past the screen bounds.
- **Responsive & Accessible**: Recalculates layout dynamically on window resize, supports light/dark themes, and honors `prefers-reduced-motion`.

## Project Structure

```text
.
├── index.html
└── README.md
```

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deploy to Vercel

This project is ready for zero-config static deployment on Vercel (`index.html` at the repository root):

1. Import this repository in [Vercel](https://vercel.com/new).
2. Keep the default settings (**Framework Preset:** `Other`, **Output Directory:** `.`).
3. Click **Deploy**.
