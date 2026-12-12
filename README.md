<div align="center">

# Anugrah K S — Interactive Developer Portfolio

[![Astro](https://img.shields.io/badge/Astro-5.7-BC52EE?style=for-the-badge&logo=astro&logoColor=white)](https://astro.build/)
[![Three.js](https://img.shields.io/badge/Three.js-0.184-000000?style=for-the-badge&logo=threedotjs&logoColor=white)](https://threejs.org/)
[![GSAP](https://img.shields.io/badge/GSAP-3.13-88CE02?style=for-the-badge&logo=greensock&logoColor=black)](https://gsap.com/)
[![Sass](https://img.shields.io/badge/Sass-SCSS-CC6699?style=for-the-badge&logo=sass&logoColor=white)](https://sass-lang.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

**Live Site:** [anugrahks.dev](https://anugrahks.dev) · **GitHub Pages:** [anugrahks19.github.io](https://anugrahks19.github.io/)

**An editorial, grid-based interactive developer portfolio combining Astro static-site speed, custom Three.js WebGL flow canvases, GSAP timeline choreography, and Lenis smooth scrolling.**

</div>

---

## Overview

This repository contains the official source code for **Anugrah K S's** personal developer portfolio. Engineered to stand out from templated static sites, it pairs an editorial typographic grid (`Bigger Display`, `PP Editorial New`, `PP Fraktion Mono`) with hardware-accelerated **Three.js** interactive WebGL meshes, **GSAP** entrance/scroll timelines, and **Lenis** inertial scrolling — while compiling down to a fast static bundle via **Astro 5** and automated GitHub Actions deployment.

---

## Problems Solved

| Creative Portfolio Engineering Challenge | How This Portfolio Solves It |
| :--- | :--- |
| **Heavy JavaScript payloads hurting initial paint:** Rich WebGL portfolios often ship bloated SPA bundles that stall first render. | Built on **Astro 5 Static Site Generation (SSG)** so editorial HTML and typography render immediately while interactive Three.js and GSAP islands hydrate cleanly. |
| **Flat, generic developer templates:** Standard card grids fail to showcase frontend engineering craft and motion sensibility. | Combines a custom **Three.js interactive flow canvas (`AFlowCanvas.astro`)**, modular SCSS CSS-variable architecture, and GSAP timeline/stroke animations. |
| **Janky native scrolling across trackpads and mice:** Synchronizing WebGL visuals with scroll feels harsh without smoothed interpolation. | Integrates **Lenis** smooth scrolling synchronized with GSAP timelines for fluid, natural scroll deceleration. |

---

## System Architecture

```mermaid
flowchart TD
    subgraph Static["Astro 5 Static Site Generation (SSG)"]
        PAGES["Astro Pages & Layouts"]
        COMP["Modular Astro Components\n(AFlowCanvas, ASeparator, Grid Sections)"]
        FONTS["Self-Hosted Editorial Typography\n(Bigger Display, PP Editorial New, PP Fraktion Mono)"]
        SCSS["Modular SCSS + CSS Custom Properties\n(Autoprefixer + modern-normalize)"]
    end

    subgraph Runtime["Client-Side Interactive Layer"]
        THREE["Three.js WebGL Mesh / Flow Canvas"]
        GSAP["GSAP 3.13 Timelines & Intro Choreography"]
        LENIS["Lenis Smooth Scroll Engine"]
    end

    subgraph Deploy["CI / CD"]
        GHA[".github/workflows/deploy.yml"]
        HOST["Static Hosting (anugrahks.dev / GitHub Pages)"]
    end

    PAGES --> COMP & FONTS & SCSS
    COMP --> THREE & GSAP & LENIS
    Static & Runtime --> GHA --> HOST
```

---

## Rendering & Interaction Flow

```mermaid
flowchart LR
    REQ["Visitor Opens anugrahks.dev"] --> HTML["Pre-Rendered Astro HTML\n+ Self-Hosted WOFF2 Fonts"]
    HTML --> INTRO["GSAP Intro Timeline\n(Stroke & Editorial Reveal)"]
    INTRO --> CANVAS["Three.js AFlowCanvas\nPointer & Grid Mesh Loop"]
    CANVAS --> SCROLL["Lenis Smooth Scroll\nSynchronized Section Transitions"]
```

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Framework & SSG** | Astro `5.7`, TypeScript |
| **3D & WebGL** | Three.js `0.184` (`@types/three`) |
| **Motion & Scroll** | GSAP `3.13`, Lenis `1.3` |
| **Styling & Typography** | Sass (SCSS), PostCSS + Autoprefixer, `modern-normalize`, self-hosted WOFF2 typography |
| **Deployment** | GitHub Actions (`.github/workflows/deploy.yml`) |

---

## Project Structure

```text
My_Portfolio/
├── astro.config.mjs                # Astro SSG configuration
├── package.json                    # Dependencies and npm scripts
├── tsconfig.json                   # TypeScript configuration
├── postcss.config.cjs              # PostCSS / Autoprefixer setup
├── .github/workflows/deploy.yml    # Automated build & deployment workflow
├── public/
│   ├── fonts/                      # Self-hosted Bigger Display, PP Editorial New & PP Fraktion Mono
│   └── icons/                      # Favicons & PWA webmanifest
└── src/
    ├── components/                 # AFlowCanvas.astro, ASeparator.astro & UI sections
    └── ...                         # Pages, layouts, styles & scripts
```

---

## Getting Started

### Prerequisites
- **Node.js 20+** and **npm**

### Local Development

```bash
# 1. Clone the repository
git clone https://github.com/anugrahks19/My_Portfolio.git
cd My_Portfolio

# 2. Install dependencies
npm install

# 3. Start the Astro dev server
npm run dev
```

Open `http://localhost:4321/` in your browser.

### Production Build & Preview

```bash
npm run build
npm run preview
```

---

## License

Licensed under the **Creative Commons Attribution-NonCommercial 4.0 International License** ([LICENSE.md](LICENSE.md)).

- You are free to study, dissect, and adapt this project for non-commercial learning with attribution.
- Commercial resale, redistribution, or commercial use is not permitted without explicit permission.
