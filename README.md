# Solar System 3D Viewer

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Launch%20App-blue?style=for-the-badge&logo=github)](https://rayboorsma1960.github.io/solar-system/)
[![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-lightgrey?style=for-the-badge)](#license)

A free browser-based interactive 3D Solar System viewer with realistic NASA textures. Explore all 8 planets, learn fun facts, and export STL files for 3D printing. No install required — runs in any browser on **desktop, mobile (Android & iOS), and Windows**.

## [Launch the App](https://rayboorsma1960.github.io/solar-system/)

## Features

### Realistic 3D Solar System
- **Sun + all 8 planets** with NASA texture maps (Solar System Scope, CC BY 4.0)
- **Saturn's rings** with textured ring geometry
- **Starfield background** with 8,000 stars
- **Orbital animation** with adjustable speed (0.1x to 20x)

### Interactive Exploration
- **Click any planet** to fly to it with smooth camera animation
- **Info panel** with diameter, mass, distance, orbital period, atmosphere, and fun facts
- **Orbit controls** — drag to rotate, scroll to zoom, right-click to pan
- **Two view modes** — Compact (evenly spaced) and Realistic Spacing (logarithmic)

### 3D Print Ready
- **Export individual planets** as watertight STL files
- **Export full solar system** — all planets on concentric orbit rings on a base plate
- Watertight manifold geometry — no repair needed
- Sized to fit a 256mm build plate (Bambu Lab / Prusa)

### Cross-Platform
- Works on **Windows**, **macOS**, and **Linux**
- Fully responsive on **Android** and **iOS** devices
- Mobile drawer menu with touch-friendly controls
- No install, no signup — just open and explore

## How to Use

1. **Open the app** — [rayboorsma1960.github.io/solar-system](https://rayboorsma1960.github.io/solar-system/)
2. **Explore** — drag to orbit the solar system, scroll to zoom
3. **Click a planet** — camera flies to it and shows detailed info
4. **Adjust settings** — change view mode, speed, toggle orbit lines and labels
5. **Export STL** — export a single planet or the full solar system for 3D printing

## Technical Details

- Single HTML file — no dependencies, no build step, no server required
- Three.js for 3D rendering with CSS2D labels
- NASA texture maps via CDN (Solar System Scope, CC BY 4.0)
- Square-root scaling for planet sizes, logarithmic scaling for distances
- Watertight manifold geometry for reliable 3D printing
- ASCII STL export with orbit torus tubes and base plate

## Links

- **Live App**: [rayboorsma1960.github.io/solar-system](https://rayboorsma1960.github.io/solar-system/)

## License

All rights reserved.
