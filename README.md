# Tala: Dragonchaser

**3D Action RPG Boss Rush** — One girl, one dragon, a shattered spire.

Inspired by *Windwing* (Unity WebGL), built with **Three.js + React Three Fiber + Rapier**.

---

## 🎯 Vision

> *Tala, last Windchaser, climbs the Shattered Spire to free Vyrax the Stormwyrm from Void corruption. One boss. Three phases. Master the wind.*

---

## 📁 Project Structure

```
tala-dragonchaser/
├── docs/                    # Documentation
│   ├── TASKS.md            # Complete task breakdown (7 phases, 200+ tasks)
│   ├── GDD.md              # Game Design Document
│   ├── TECH_SPEC.md        # Technical Specification
│   ├── PROJECT_STATUS.md   # Live status tracker
│   └── QUICKSTART.md       # Dev setup guide
├── src/                    # Source code (empty - Phase 0)
│   ├── core/               # Engine-agnostic systems
│   ├── gameplay/           # Player, boss, enemies, combat
│   ├── world/              # Arena, atmosphere, collectibles
│   ├── ui/                 # React UI (HUD, menus, prompts)
│   ├── audio/              # Adaptive music, ElevenLabs voice, SFX
│   └── assets/             # Loader, models, shaders, pipeline
├── public/                 # Static assets
├── build/                  # Build output (gitignored)
├── tests/                  # Test files
├── package.json
├── tsconfig.json
├── vite.config.ts
└── README.md               # This file
```

---

## 🚀 Quick Start

```bash
# 1. Install deps
npm install

# 2. Dev server
npm run dev

# 3. Build for production
npm run build

# 4. Preview build
npm run preview
```

---

## 🛠 Tech Stack

| Layer | Technology |
|-------|------------|
| **Framework** | Vite + React 18 + TypeScript |
| **3D** | Three.js + @react-three/fiber + @react-three/drei |
| **Physics** | @react-three/rapier (Rapier WASM) |
| **Post-FX** | @react-three/postprocessing |
| **State** | Zustand + Jotai |
| **Animation** | drei/Mixer + custom state machine |
| **Build** | Vite (esbuild + Rollup) |
| **Deploy** | GitHub Pages + Vercel |

---

## 📋 Current Phase: **Phase 0 — Foundation**

| Milestone | Target | Status |
|-----------|--------|--------|
| M1: Greybox | Week 4 end | ⬜ |
| M2: Vertical Slice | Week 9 end | ⬜ |
| M3: Content Complete | Week 15 end | ⬜ |
| M4: Polish Complete | Week 18 end | ⬜ |
| M5: Ship Ready | Week 20 end | ⬜ |

**Next:** `npm install` → setup project structure → greybox player + camera

---

## 🛠 Tech Stack

| Element | Detail |
|---------|--------|
| **Protagonist** | Tala — Windchaser, staff, cloak, fly/dash/cast |
| **Boss** | Vyrax, the Stormwyrm — 3 phases, 15m dragon |
| **Core Mechanic** | Wind Resonance — absorb, redirect, unleash |
| **Abilities** | Wind Slash / Gale Burst / Tempest Ray + ULT |
| **Structure** | Tutorial → Wave Gauntlet → 3-Phase Boss Fight |
| **World** | Vertical Spire (5 tiers), echo stones, environmental narrative |

---

## 📚 Documentation

- **[TASKS.md](docs/TASKS.md)** — 200+ tasks across 7 phases
- **[GDD.md](docs/GDD.md)** — Full game design (mechanics, boss, world, audio)
- **[TECH_SPEC.md](docs/TECH_SPEC.md)** — Architecture, ECS, physics, shaders, build
- **[PROJECT_STATUS.md](docs/PROJECT_STATUS.md)** — Live tracker (update daily)

---

## 🎨 Asset Pipeline

```
Meshy.ai (text-to-3D) → GLB → Blender (optimize/rig/animate) 
→ gltf-transform (Draco + WebP + LOD) → Three.js
```

**Targets:** Tala ~2.5MB, Dragon ~8MB, Arena ~5MB, Total ~18.5MB compressed

---

## 🎵 Audio

- **ElevenLabs**: Narrator, Dragon voice, Tala efforts
- **Adaptive Music**: 5 stems (Base/Tension/Combat/Climax/Victory)
- **SFX**: Spatial, pooled, priority-based

---

## ♿ Accessibility Targets

- Colorblind modes (3 + custom)
- Reduce motion (shake, blur, chromatic aberration)
- Auto-lock strength slider
- Independent difficulty sliders
- Full remapping, scalable UI, subtitles

---

## 📦 Scope Boundary (v1.0)

| In Scope | Out of Scope |
|----------|--------------|
| Single-player boss rush | Multiplayer/Co-op |
| One deep boss (3 phases) | Multiple bosses |
| Vertical spire world | Open world |
| Fixed abilities, mastery | Skill trees, loot |
| Environmental narrative | Dialogue choices |

---

## 📈 Success Metrics

| Metric | Target |
|--------|--------|
| First Completion (Normal) | > 60% |
| Avg First Kill Time | 25-40 min |
| Boss Retry Count | 3-8 |
| True Ending Unlock | > 15% |
| Performance | 60fps desktop / 30fps mobile |
| Bundle (gz) | < 150KB initial, < 500KB total |

---

## 🤝 Credits

- **Inspiration**: Windwing by @satyaxbt (OpenGame.io)
- **3D Assets**: Meshy.ai
- **Voice/SFX**: ElevenLabs
- **Engine**: Three.js, React Three Fiber, Rapier, pmndrs ecosystem

---

## 📄 License

MIT — Free to use, modify, distribute.

---

*Last updated: December 2024 — Phase 0: Foundation*