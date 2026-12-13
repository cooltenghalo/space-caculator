# Space TT&C Calculator (Orbital Mechanics Toolbox)

> A zero-dependency, single-file calculator for space telemetry, tracking & command (TT&C) formulas. Pure front-end — open it in any browser, no install, no build.

[中文](README.md) | **English**

[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![HTML](https://img.shields.io/badge/HTML-single%20file-orange.svg)](index.html)
[![No dependencies](https://img.shields.io/badge/dependencies-zero-green.svg)](#)

## 🖼️ Preview

| Main UI | TLE Parser |
|:---:|:---:|
| ![main](docs/main.jpg) | ![tle](docs/tle.jpg) |

| Pass Profile | 3D Orbit |
|:---:|:---:|
| ![chart](docs/chart.jpg) | ![orbit3d](docs/orbit3d.jpg) |

## 🚀 Live Demo & Source

- **Repository**: https://github.com/cooltenghalo/space-caculator
- **Live demo (GitHub Pages)**: https://cooltenghalo.github.io/space-caculator/

Just download `index.html` and double-click, or deploy to any static host (GitHub Pages / Vercel / Netlify).

**No install, no build, works offline** (except Chart.js / Three.js CDN).

## ✨ 16 Modules

### Core Orbital Mechanics
| Module | Features |
|---|---|
| Orbit Basics | Period T, circular velocity, escape velocity, perigee/apogee speed (vis-viva) |
| Kepler Equation | M → E → ν via Newton iteration (1e-12 precision) |
| Classical Elements ⇄ r/v | coe2rv / rv2coe (with circular & equatorial orbit edge cases) |

| **3D Visualization** | Render Earth + orbit + satellite in Three.js (drag to rotate) |

### Propagation
| Module | Features |
|---|---|
| Orbit Propagation | Given t₀ elements + Δt, propagate via two-body |
| Batch Propagation | Time-series table, one-click CSV export (BOM for Excel) |
| J2 Perturbation | Long-term drift: Ω̇ / ω̇ / Ṁ (validated vs ISS) |
| TLE Parser | Paste NORAD two-line element, auto-extract elements + epoch |

### Coordinates & Tracking
| Module | Features |
|---|---|
| ECI ↔ ECEF | Via Greenwich Sidereal Time |
| Single-station Tracking | El / Az / ρ (SEZ frame) |
| Multi-station Visibility | Batch ground stations, auto mark visible (localStorage persistent) |
| Pass Profile | Chart.js El / Az / ρ vs time curves |

### Link Budget
| Module | Features |
|---|---|
| TT&C Link | FSPL, received power, C/N₀, Doppler shift |
| Link Parameters | C/N₀ → Eb/N₀ → margin (auto ✅/⚠️/❌) |

### Utilities
| Module | Features |
|---|---|
| Visibility Arc | Max central angle, slant range, pass duration |
| Time System | UTC ↔ Julian Date / MJD |

## 🔬 Numerical Validation

Every core formula is verified against standard textbook cases:

| Test | Result | Reference |
|---|---|---|
| 500 km LEO period | 94.47 min | ~94.5 min ✅ |
| M=30°, e=0.1 → ν | 36.41° | ~36.4° ✅ |
| 2000km @ 2.2GHz FSPL | 165.32 dB | ~165 dB ✅ |
| 500km / 5° elevation arc | 14.22 min | ~14 min ✅ |
| coe2rv → rv2coe roundtrip | < 0.001° error | — ✅ |
| ISS J2 node precession | -4.944°/day | ~-5°/day ✅ |
| TLE parse (ISS) | a=6795km, period 92.9min | Real ISS ✅ |

## 🎯 Use Cases

- Spacecraft / TT&C engineers (quick formula lookup)
- Simulation developers (verify before AFSIM / STK)
- Orbital mechanics students / researchers
- Anyone needing fast orbit parameter checks

## 🤝 Contribute

Issues & PRs welcome! Wishlist:

- [ ] Fetch TLE online from Celestrak API
- [ ] J2 short-period + higher-order perturbations
- [ ] AFSIM output format adapter
- [ ] Ground track map projection
- [ ] WeChat Mini Program packaging

## 📄 License

MIT License — free to use, modify, distribute.

## 🙏 Credits

- Formulas: *Orbital Mechanics for Engineering Students* (Curtis)
- Chart.js for visualization
- Three.js for 3D rendering
