<div align="center">

# 🌸 LILIES-FOR-AISHAAA

**An interactive 3D WebGL blooming pink lilies bouquet — mobile-optimised for silky 60 FPS on phones & laptops.**

[![Live on Vercel](https://img.shields.io/badge/Live%20Website-Vercel-f25485?style=for-the-badge&logo=vercel&logoColor=white)](https://lilies-for-aishaaa.vercel.app)
[![WebGL 3D](https://img.shields.io/badge/Renderer-WebGL%203D-ff85b3?style=for-the-badge&logo=webgl&logoColor=white)](index.html)
[![GitHub Repo](https://img.shields.io/badge/GitHub-LILIES--FOR--AISHAAA-181717?style=for-the-badge&logo=github)](https://github.com/krrish-codes-it/LILIES-FOR-AISHAAA)

---

### 🔗 Live Deployment & Repository Links
- **Live Website (Vercel):** [https://lilies-for-aishaaa.vercel.app](https://lilies-for-aishaaa.vercel.app)
- **Vercel Project:** [https://vercel.com/krrish21/lilies-for-aishaaa](https://vercel.com/krrish21/lilies-for-aishaaa)
- **GitHub Repository:** [https://github.com/krrish-codes-it/LILIES-FOR-AISHAAA](https://github.com/krrish-codes-it/LILIES-FOR-AISHAAA)

</div>

---

## ✨ Overview

**LILIES-FOR-AISHAAA** renders a lush, procedural 3D WebGL bouquet of blooming pink lilies, a developing flower bud, a wilting lily, leafy stems, golden-tipped stamens, fine petal cilia/hair lines, and glowing geometric depth threads—with interactive mouse/touch 3D tilt, gentle organic breathing shader motion, and zero-lag mobile performance.

---

## ⚡ Mobile Performance & Zero-Lag Optimisations

| Bottleneck in Original Code | Fix Applied | Measured Result (4× CPU Mobile) |
| :--- | :--- | :--- |
| `417,480` total vertices/frame stalled phone GPUs | Adaptive mobile density (`0.34×`) with `1.38×` scaled point size | **`9 FPS → 57 FPS`** (software SwiftShader; `60+ FPS` on device GPUs) |
| `~33 MB` temporary JS arrays left alive in heap | Freed `PTS`, `HAIR`, `CONN`, `surfSamples` right after GPU upload | **`70.1 MB → 6.87 MB`** JS heap (`-90%`) |
| `preserveDrawingBuffer: true` + MSAA on `DPR=2` | `preserveDrawingBuffer: false`, `powerPreference: "high-performance"`, `DPR` capped at `1.5` on mobile | `44%` fewer pixels shaded per frame |
| Missing mobile touch tilt & viewport issues | Added `touchmove`, `touch-action: none`, `100dvh`, `visibilitychange` pause, and `prefers-reduced-motion` | Smooth mobile interaction & `0` overflow |

---

## 🗂️ Repository Structure

```text
LILIES-FOR-AISHAAA/
├── index.html      # Root WebGL 3D Lilies entry point (Vercel '/')
├── lilies.html     # Direct mirror page ('/lilies.html')
├── vercel.json     # Edge caching headers
├── .gitignore      # Excludes local & Vercel build artifacts
└── README.md       # Project documentation, benchmarks & links
```

---

## 🗺️ Project Roadmap

```mermaid
flowchart LR
    P1["Phase 1: Procedural 3D Botanical Scene\n(Petals, Stamens, Bud, Stems & Leaves)"] --> P2["Phase 2: WebGL Flow & Shimmer Shaders\n(Breathing Motion + Hair Lines)"]
    P2 --> P3["Phase 3: Mobile Zero-Lag Repair\n(6.3x FPS Boost & -90% Heap)"]
    P3 --> P4["Phase 4: GitHub & Vercel Publishing\n(LILIES-FOR-AISHAAA Live)"]
```

---

## 🚀 Quick Start

Open [`index.html`](index.html) or [`lilies.html`](lilies.html) in any browser, or run a local static server:

```bash
git clone https://github.com/krrish-codes-it/LILIES-FOR-AISHAAA.git
cd LILIES-FOR-AISHAAA
python3 -m http.server 8080
```

- **Mouse / Touch drag:** Gently tilt and explore the 3D bouquet
- **Spacebar:** Pause / Resume animation

---

<div align="center">
  Made with WebGL &amp; GLSL • Live at <a href="https://lilies-for-aishaaa.vercel.app">lilies-for-aishaaa.vercel.app</a>
</div>
