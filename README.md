<div align="center">
  <img width="80" height="80" src="public/apple-touch-icon.png" alt="VectorDrawable to SVG" />
  <h1>VectorDrawable to SVG Converter</h1>

  <p>
    <a href="https://github.com/junksidetm/vector-drawable-nextjs"><img src="https://img.shields.io/badge/GitHub-Main-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub Main" /></a>
    <a href="https://codeberg.org/mrdarksidetm/vector-drawable-nextjs"><img src="https://img.shields.io/badge/Codeberg-Mirror-2185d0?style=flat-square&logo=codeberg&logoColor=white" alt="Codeberg Mirror" /></a>
    <a href="https://gitlab.com/mrdarksidetm/vector-drawable-nextjs"><img src="https://img.shields.io/badge/GitLab-Mirror-fc6d26?style=flat-square&logo=gitlab&logoColor=white" alt="GitLab Mirror" /></a>
    <a href="https://github.com/mrdarksidetm/vector-drawable-nextjs/actions/workflows/deploy.yml"><img src="https://github.com/mrdarksidetm/vector-drawable-nextjs/actions/workflows/deploy.yml/badge.svg" alt="Deploy to GitHub Pages" /></a>
    <img src="https://img.shields.io/badge/Next.js-13.1.6-black?style=flat-square&logo=nextdotjs" alt="Next.js" />
    <img src="https://img.shields.io/badge/React-18.2.0-blue?style=flat-square&logo=react" alt="React" />
    <img src="https://img.shields.io/badge/CodeMirror-6-darkgreen?style=flat-square" alt="CodeMirror 6" />
    <a href="LICENSE"><img src="https://img.shields.io/badge/License-MIT-yellow.svg?style=flat-square" alt="License: MIT" /></a>
  </p>
</div>

  <p><b>Real-time side-by-side Android Vector Drawable XML editor & live SVG preview.</b><br>It can create SVG to Android Vector Drawable XMLs and Vice Versa instantly. Click on the button below to try it out.</p>

<div align="center">
  <a href="https://junksidetm.github.io/vector-drawable-nextjs/" target="_blank" rel="noopener noreferrer">
    <img src="https://raw.githubusercontent.com/mrdarksidetm/assests/2059cd31ecfc7cd57fab1d30a4baa11810783b48/Images/badges/SVG%20-%20Version/Website%20Badge.svg" alt="Live Demo on GitHub Pages" width="300">
  </a>
</div>


---

## 🌟 Acknowledgement & Credits

This project is a fork of [**seanghay/vector-drawable-nextjs**](https://github.com/seanghay/vector-drawable-nextjs) and is powered by the core engine [**vector-drawable-svg**](https://github.com/seanghay/vector-drawable-svg).

- **Original Creator & Core Engine**: [@seanghay](https://github.com/seanghay)
- **Original App**: [vd.floo.app](https://vd.floo.app/)
- **Upstream Repository**: [seanghay/vector-drawable-nextjs](https://github.com/seanghay/vector-drawable-nextjs)

All credits for the core conversion parser and original sleek design language belong to [@seanghay](https://github.com/seanghay). Please support the original creator with a star! ⭐

---

## 🚀 Key Improvements in this Fork

### 1. ⚡ Side-by-Side Dual-Pane Workspace
* Real-time Android Vector Drawable `<vector ...>` XML editor on the left pane feeding live SVG preview on the right pane.
* Instant conversion on every keystroke with live syntax error feedback.

### 2. 📱 Adaptive Segmented Mobile View (≤ 768px)
* Seamless Material 3 segmented tab switcher (`XML Editor` | `Live Preview`) exclusively on mobile viewports.
* **Intelligent Auto-Switching**: Automatically flips to the `Live Preview` tab immediately whenever a sample is loaded or an XML file is dropped.
* Retains full desktop side-by-side dual-pane grid on laptops, tablets, and wide displays (`> 768px`).

### 3. 🛡️ Always-On Word Wrapping & Zero Layout Blowout
* CodeMirror `@codemirror/view` line wrapping enabled by default.
* Interactive `Wrap: ON / OFF` toggle button with active state badge in the XML toolbar.
* Strict CSS Grid `minmax(0, 1fr)` architecture and `word-break: break-all` prevent long `android:pathData` strings from pushing the preview off-screen.

### 4. 🧩 SSR-Decoupled Dynamic Architecture
* CodeMirror decoupled via `next/dynamic` with `ssr: false` and monospace placeholder loader, eliminating SSR/hydration mismatches during static export.
* Explicit `<meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0" />` meta tag for optimal mobile rendering.

### 5. 💻 Interactive Material 3 CLI Card Footer
* Compact terminal card featuring the companion CLI command:
  ```bash
  npx vector-drawable-svg my-drawable.xml out.svg
  ```
* 1-tap clipboard copy with animated visual confirmation.
* Normalized 24px GitHub vector logo with smooth hover scale and credits pills.

### 6. 🔄 Live Bidirectional Conversion (SVG ⇄ Android Vector XML)
* **Auto-Detecting Upload & Dropzone:** Accepts both `.svg` and `.xml` files. Dropping an SVG converts it to Android Vector XML on the fly; dropping Vector XML converts it to SVG with instant live preview.
* **Vice-Versa Swap:** 1-click `⇄ Vice-Versa` button swaps conversion directions and formats live in the editor.
* **Dual-Format Export:** Instant `Download SVG`, `Download XML`, `Copy SVG Code`, and `Copy Vector XML` actions.

### 7. 📋 One-Click Markup Copy & Download
* Instant "Copy SVG" and "Copy Vector XML" buttons copy clean code directly to your clipboard.
* Dedicated "Download SVG" and "Download XML" buttons save your assets directly to disk.

### 8. 🧪 One-Click Sample Loader & File Drag-and-Drop
* Built-in Vector Drawable and SVG sample loaders for immediate testing.
* Full drag-and-drop and file picker support populating both the editor and the preview instantly.

### 9. 🎨 Enhanced Preview Background Modes
* Switch between **Dark**, **Grid / Checkerboard** (for transparent path inspection), and **Light** backgrounds to test vectors with any fill or stroke color.

### 10. 🏷️ Android Resource Overrides Support
* Expandable resource override editor allowing you to resolve Android resource references such as `@color/accent` and `@dimen/size`.

### 11. 🌐 Automated GitHub Pages CI/CD
* Zero-configuration deployment via GitHub Actions (`.github/workflows/deploy.yml`) building static exports and publishing to GitHub Pages on every push to `main`.

---

## 💻 CLI Usage

You can also run the conversion directly in your terminal via `npx`:

```shell
npx vector-drawable-svg my-drawable.xml out.svg
```

---

## 🛠️ Development & Deployment

### Local Development
```shell
npm install
npm run dev
```

### Static Export Build
```shell
npm run build
```
Static export bundle is output to `./out` ready for deployment to GitHub Pages, Cloudflare Pages, or Netlify.

### Docker Deployment
```shell
docker compose up -d
```

---

## 🌐 Source Mirrors

- **Main (GitHub)**: [github.com/mrdarksidetm/vector-drawable-nextjs](https://github.com/junksidetm/vector-drawable-nextjs)
- **Mirror (Codeberg)**: [codeberg.org/mrdarksidetm/vector-drawable-nextjs](https://codeberg.org/mrdarksidetm/vector-drawable-nextjs)
- **Mirror (GitLab)**: [gitlab.com/mrdarksidetm/vector-drawable-nextjs](https://gitlab.com/mrdarksidetm/vector-drawable-nextjs)
- **Upstream Source**: [github.com/seanghay/vector-drawable-nextjs](https://github.com/seanghay/vector-drawable-nextjs)

---

## 📄 License

MIT — See [LICENSE](LICENSE) for details.

---

<div align="center">
<a href="https://github.com/junksidetm/junksidetm.github.io">
  <img src="https://raw.githubusercontent.com/mrdarksidetm/assests/981a029b9f59b8ed581bbee9be318c86da52dcca/Images/Codium/Codium%20Banner/SVG/Codium%20-%20Banner%20Black.svg" width="360"></a>
<br><br>
<sub>
<p>This repository is a part of `"Codeium"`. A part of Darkside Studio.
</p>
</sub>
<p><b><sub>© 2026 Abhijeet Yadav.  All rights reserved. All logos are Copyright Law </sub></b></p>
